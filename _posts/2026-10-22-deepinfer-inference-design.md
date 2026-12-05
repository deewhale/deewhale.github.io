---
layout: post
title: "DeepInfer 推理优化原理及与 vLLM、SGLang 的比较"
description: "从推理引擎的请求调度、计算布局与跨轮状态职责出发，深入拆解 DeepInfer 的 Wide EP 与 EPLB、DSpark 动态验证预算、ZOS 异步状态修正及 YoCo 有限重放机制，并与 vLLM、SGLang 的对应实现进行横向对照。"
image: "/assets/images/posts/deepinfer-inference-design-mechanism.png"
image_alt: "DeepInfer DSpark 稳态解码的三次决策：CPU 使用历史置信信息确定总预算，GPU 用较新信息分配验证长度，目标模型与采样器决定真实接受，并通过修正序列及 KV 长度补齐异步状态"
date: 2026-10-22 10:47:23 +0800
display_date: 2026-10-22
last_modified_at: 2026-10-29 19:49:24 +0800
categories: [模型与推理, 开源拆解]
tags: [DeepInfer, LLM 推理, MoE, 投机解码, vLLM, SGLang]
---

DeepInfer 是 DeepSeek 开源的大模型推理引擎。从系统职责划分看，模型权重定义了前向计算的数学规则，推理引擎则负责把这套规则映射到真实的多卡硬件与动态请求负载上：将权重切分并安放到计算设备、在持续到达与结束的请求流中调度每轮执行批量、并维护每条序列的上下文缓存与采样状态。

当前公开的 DeepInfer 基线（提交 `9bd9cf243fc53ef9afbf8f04d391d989117d6ab9`）聚焦于 `DeepSeek-V4.1-Flash` 模型，主要面向 NVIDIA SM100 与 Huawei Ascend 950 硬件，提供离线 LLM API、内部调度器、设备 KV 管理、模型执行与采样等核心执行层能力；在线服务协议、分布式 KV 存储、视觉编码/Prefill/Decode 拆分部署及跨副本负载均衡仍需由外层服务架构承接。配套的 DeepSeek Recipe 负责协议、会话与 token 序列的转换，HTTP 传输与工具执行由调用方提供。正如官方 README 所说明，DeepInfer 最初主要基于 vLLM 并受 SGLang、TensorRT-LLM 启发，研究它的核心价值在于观察面向特定 MoE 架构的整条计算与状态优化链如何严密咬合。

下文先沿着单条请求的生命周期梳理引擎边界，再深入拆解四项核心优化——**Wide EP 与 EPLB、DSpark 动态验证预算、ZOS 异步调度状态修正、YoCo 有限重放（SWA Bounded Replay）**——并将每一项与 vLLM（开发主线 `fc9b7e6`）和 SGLang（开发主线 `780a5b1`）的对应实现进行横向对比，最后厘清吞吐记账口径与工程接入条件。

## 一、请求生命周期与引擎执行边界

从官方 `examples/offline_inference.py`（包含文本与图像回归输入，统计困惑度与草稿接受率，并支持结构化输出检查）追踪 `LLM.generate` 的调用链，可以清晰看到一条请求如何转化为受调度管理的执行对象：

1. **接入与预处理**：`LLM._add_request` 分配请求 ID、执行分词并复制采样参数；`LLMEngine.add_request` 校验空输入、token 范围与多模态元数据。若请求启用结构化输出，需先异步编译 grammar matcher，编译就绪后才进入待调度队列。
2. **调度与执行闭环**：围绕 `Sequence` 对象保存输入位置、已生成 token、草稿、采样状态及 KV 缓存，在连续的 `step` 中推进。

```text
prompt / token IDs + SamplingParams
        │
        ▼
LLMEngine.add_request ──► 校验输入 + 异步编译 Grammar Matcher（若启用）
        │
        ▼
waiting 队列（等待首次 Prefill 与 KV 缓存槽位）
        │
        ▼
Scheduler ──► 选择 Prefill / Decode 工作、分配缓存与本轮 Query 预算
        │     （支持抢占、忽略与资源回收）
        ▼
Worker / ModelRunner ──► 多卡并行执行前向计算（Wide EP / YoCo / CUDA Graph）
        │
        ▼
Sampler ──► 校验结构化 Mask、验证草稿、采样并判断终止条件
        │
        ▼
更新 Sequence、KV 缓存与请求输出 ──► 未结束请求回流参与下一轮 Step
```

在这条执行主线中，有两个基础认知贯穿后续全部优化：

- **Step 数与输出 Token 数解耦**：启用投机解码后，单轮 step 可推进多个有效 token，调度频率、单步耗时与有效产出之间形成多维权衡。
- **引擎内调度与服务外路由分层**：DeepInfer 解决的是单实例内部“本轮跑哪些序列、如何利用设备算力与显存”的问题；跨实例的请求路由、分布式前缀缓存共享与 P/D 分离编排属于外层服务控制面。同时，Prefill（高输入批量、计算密集）与 Decode（低单请求批量、访存密集）虽然共享同一套模型权重，在并行规模与调度策略上却需要差异化配置。

## 二、Wide EP 与 EPLB：MoE 层的跨卡聚合与负载均衡

在 MoE（Mixture of Experts）架构中，Attention 层必须沿各自请求独立访问对应的上下文 KV，而 MoE 专家层则允许把来自不同请求、但被 router 路由到同一个专家的 token 汇聚起来批量计算。DeepInfer 利用这一层间结构差异，组合了 **Attention 数据并行（DP）与专家并行（EP）**。

在 Attention DP 中，不同 rank（并行进程）分别处理不同请求及其局部注意力状态；进入 MoE 层后，router 为每个 token 确定目标专家，通过 `dispatch` 通信将 token 发送至持有对应专家权重的 rank，完成专家矩阵计算后再经 `combine` 通信送回原请求位置。专家权重按布局常驻设备，跨卡流转的仅是 token 隐状态。

这种布局在 Decode 阶段价值尤为突出：单条请求每轮只贡献少量 token，将多卡请求在专家层聚合，能够显著扩大专家矩阵乘法的有效批量，摊薄专家权重的显存访存开销。官方生产设计对两阶段给出明确区分：

- **Prefill 阶段**：采用较小规模的 **EP2–8 / DP2–8**，优先满足显存容纳并控制通信域；
- **Decode 阶段**：在超节点内部扩展至 **EP64–128 / DP64–128**，最大化专家汇聚批量。源码同时支持 balanced CP（上下文并行），当前该期生产配置暂未启用 CP。

大 EP 域同时带来了两项系统约束：一是慢速跨节点网络或低并发下，dispatch/combine 通信会抵消批量收益；二是整个大 EP 实例构成单一通信域，单卡故障可能波及整个实例，需要依赖集群层的容量冗余、请求改路由与健康设备重组来保障服务可用性。

### 1. EPLB 的四步闭环与逻辑专家还原

由于专家访问量随输入语义动态倾斜，静态均匀切分专家权重无法避免热点 rank 拖慢整组同步。DeepInfer 的专家并行负载均衡（EPLB）明确区分两个对象：**logical expert**（模型架构定义的逻辑专家）与 **physical expert**（实际部署在设备物理槽位中的一份权重副本）。单个热门逻辑专家可以拥有多个物理副本以分摊流量。

`model_executor/eplb` 的重排链路包含四个严格衔接的阶段：

1. **槽位计数采集**：每层记录各物理槽位每轮接收的 token 数，写入滑动历史窗口。
2. **逻辑负载还原**：按当前 `physical -> logical` 映射合并同逻辑专家的多个副本计数，并在 EP 组内聚合，恢复每个逻辑专家的真实历史总需求。如果跳过这一步而直接看单槽位热度，已经拆分过副本的热门专家会被误判为低负载。
3. **冗余副本分配与槽位放置**：先确定每个逻辑专家应分配多少份副本，再将物理副本放入各 rank 的有限槽位中。
4. **安全权重搬移与映射发布**：`shuffle.py` 规划本地复用、卡内复制与跨卡权重迁移，原位更新时防止源权重被提前覆盖；全部权重就位后，才原子发布新的 `physical -> logical`、`logical -> physical` 映射及副本计数。

### 2. 基于历史峰值的副本分配与放置逻辑

`rebalance_experts_global` 接收跨多 step、多 MoE 层的逻辑专家历史统计、物理槽位总数及单 rank 槽位上限。算法先保证每个逻辑专家至少拥有 1 份副本，再逐个分配冗余槽位，决策目标不是简单的窗口平均热度，而是**降低各历史 step 最高每副本负载之和**。

以一个最小 3 专家、2 个历史 step 的算例推演（初始各 1 份副本，另有 1 个空闲冗余槽位）：

| 历史 Step | 专家 0 负载 | 专家 1 负载 | 专家 2 负载 | 当前最高每副本负载 |
| --- | ---: | ---: | ---: | ---: |
| Step 1 | 12 | 4 | 1 | 12 |
| Step 2 | 2 | 10 | 1 | 10 |

初始两步峰值之和为 $12 + 10 = 22$：
- 若冗余副本分给**专家 0**（按均分估计其负载降为 6 和 1），两步峰值变为 6 与 10，总目标降至 **16**；
- 若分给**专家 1**（负载降为 2 和 5），两步峰值变为 12 与 5，总目标为 **17**；
- 若分给**专家 2**，峰值仍为 **22**。

贪心策略因此将副本分配给专家 0。副本数确定后，`_batch_greedy_indices` 在有限槽位约束下执行放置，考察将副本放入不同 rank 后各历史 step 的最大 rank 负载变化——由此区分“总负载相近但同时变热”与“错峰变热”的专家组合。官方 `tests/models/test_eplb_policy.py` 校验映射自洽、确定性及尖峰/全零负载等不变量，而实际工程收益还需权衡最慢 rank 延迟下降与重排周期带来的权重搬移开销。

### 3. 与 vLLM、SGLang 的专家并行与重叠对比

| 引擎 | EP 组织与 EPLB 机制 | 通信/计算重叠侧重点 |
| --- | --- | --- |
| **DeepInfer** | Attention DP + Wide EP；逻辑负载还原、历史峰值贪心副本分配、`_batch_greedy_indices` 槽位放置与 `shuffle.py` 安全搬移 | 与后文 ZOS 异步调度配合（侧重 CPU 调度与 GPU 执行重叠）；面向 V4.1-Flash 与 SM100/Ascend 950 深度联调 |
| **vLLM (`fc9b7e6`)** | EP 组描述为 `TP × DP`（TP=1 时等价于 Attention DP + MoE EP）；支持窗口统计、冗余专家、周期与异步 EPLB；额外副本与 KV 竞争显存 | 覆盖多模型与多 backend 组合，强调通用部署灵活性 |
| **SGLang (`780a5b1`)** | `EPLBManager` 依据专家激活统计生成新位置元数据，按层分批更新权重与映射 | 提供 **TBO / SBO**（设备内穿插 micro-batch 计算与 dispatch/combine，或借通信 hook 隐藏共享专家计算），与 CPU/GPU 重叠正交 |

## 三、DSpark：融合置信前缀与硬件曲线的动态验证预算

Wide EP 提升固定工作量的执行效率，**DSpark** 则动态优化每轮投入投机解码的验证工作量。理解投机解码预算，必须严格区分三种长度：草稿模型生成的 token 数、本轮送入目标模型验证的位置数，以及最终被连续接受的有效 token 数。前两者决定计算开销，只有第三者决定真实输出推进。

DeepInfer 生产设计默认每轮生成 **5 个草稿 token**，并配备 confidence head 预测逐位接受机会。由于第 $k$ 个草稿只有在前面 $k-1$ 个草稿全部通过时才有效，`scheduler.hpp::process_MTPInfo` 将逐位原始 confidence 执行前缀累乘，单独保存为 `accept_rates`，刻画每个位置实际能够贡献有效输出的期望概率。

### 1. 基础位置记账与 CUDA Graph 阶梯耗时

若本轮决定为某请求验证 $K$ 个草稿，送入目标模型的实际 query 数为 `1 + K`（即上轮最后已提交 token 加上 $K$ 个草稿 token）：前 $K$ 行 logits 依次检验草稿，若全部通过，最后一行用于采样一个额外新 token；若在某行被拒，则直接从首个拒绝行采样最终 token。`get_accept_result` 与 `finalize_verification` 将结果统一整理为“连续接受的草稿前缀 + 1 个最终采样 token”。因此，不计终止截断时，每个请求自带基础贡献 `1`，验证 5 个草稿在满接受口径下最多推进 6 个 token。

单纯设定置信度阈值无法反映真实硬件开销，因为启用 CUDA Graph 后，计算耗时随总 query 数呈**阶梯跳变**：每个捕获好的 `graph_size` 容纳一定上限的 query；增加一个低收益验证位置如果恰好越过当前图的容量上限、迫使引擎切换至更大的图，单步耗时就会陡增。

`MTPVarlen.schedule` 将模型置信信号与设备时间信号统一到同一优化目标中：先为每个请求预留基础计算预算（贡献 1），再按各候选草稿前缀的预测收益从高到低逐步追加验证位置，对每个候选总工作量匹配能容纳它的最小图，计算预计有效吞吐并保留峰值方案：

```text
候选有效吞吐 = (请求数 × 1 + 所选草稿前缀预测接受收益之和) / 预计本轮耗时

预计本轮耗时 = 对应 graph_size 的基线 Forward 时间
             + 上下文长度影响的运行时中位数修正
             + Sampler 历史耗时估计（优先匹配同请求数历史，否则回退全局）
```

这条硬件成本曲线在启动预热与 CUDA Graph 捕获阶段由 `profile_decode_perf` 实测获取（优先读缓存，无缓存则对各图 replay 测时并在 EP 组内归约），运行期间再按实际执行记录持续修正。冷启动边界同样完备：缺少硬件曲线时回退为验证全部草稿，缺少历史接受率时采用初始化填充值。

### 2. 并发区间对动态验证收益的真实影响

官方部署 Q&A 公布了 EP64 / DP64 配置下固定验证 5 草稿与动态验证的对比（吞吐为官方基于 benchmark 数据计算的估算值，单位 `tok/s/rank`）：

| 并发序列 / rank | 平均验证长度（固定 / 动态） | 平均接受长度（固定 / 动态） | 估算吞吐（固定 / 动态） | 吞吐变化 |
| ---: | ---: | ---: | ---: | ---: |
| 16 | 5 / 4.44 | 3.32 / 3.24 | 4,891 / 4,816 | **−1.5%** |
| 60 | 5 / 3.58 | 3.30 / 3.21 | 13,730 / 14,466 | **+5.4%** |
| 96 | 5 / 3.24 | 3.30 / 3.15 | 16,817 / 18,660 | **+11.0%** |

这组数据清晰展现了动态验证的物理机制：动态预算并没有提高每轮的平均接受长度（甚至略有下降），而是通过剪除低收益尾部草稿，显著缩短了单步验证工作量，让**每秒执行轮数（steps/s）的增幅盖过了单轮接受长度的微降**。在 16 低并发区间，设备尚未打满，少验草稿省下的时间不足以补偿接受长度损失，因此出现 −1.5% 的负收益；官方提到的“生产工作点附近约 4–7% 收益”，其生效前提正是约 60 序列/rank 的中高并发区间。

### 3. 三套引擎动态验证机制对比

“按负载调整验证长度”分为两类粒度：一是**整批统一调 $K$**（仅响应 batch 大小），二是**按每请求前缀收益差异化分配预算**。

- **DeepInfer**：置信前缀累乘 + 启动期 graph profile 缓存 + 运行时动态修正，完整打通每请求预算与设备成本。
- **vLLM (`fc9b7e6`)**：同时支持整批查表（《Dynamic Speculative Decoding》）与每请求预算竞争（《Adaptive Verification》）。后者在启动时捕获并 profile CUDA graph 成本，除 DSpark confidence head 外还支持用在线估计器校准其他 model-based drafter 的 logits；但该快照中默认关闭，需满足 full CUDA graph 与设备决定 query 长度的 attention backend，且存在 LoRA、流水线并行等组合限制。
- **SGLang (`780a5b1`)**：区分按 batch 档位调整整批步数的 EAGLE 自适应 tier，以及 `DSparkWorkerV2` 接入的 `DSparkVerifyPlanner` 每请求规划器。后者依赖外部提供的 `--speculative-dspark-sps-table-path` 成本表；若缺省该表，系统会构造平坦成本表并警告规划退化为 verify-all。三家方案的核心工程差异，正在于硬件成本模型的采集与在线校准闭环。

## 四、ZOS 异步调度：跨轮状态修正与输出生命周期

如果 CPU 每一轮都等待 GPU 采样完成、读回接受结果后再组装下一批输入，设备就会在 CPU 后处理与调度期间出现明显空泡。DeepInfer 默认启用的 **ZOS（Zero-Overhead Batch Scheduler，借鉴 SGLang 与 NanoFlow 思路）** 通过提前准备并提交下一轮前向计算，将 CPU 控制开销隐藏在 GPU 执行之下。

然而，异步重叠引入了一个核心状态一致性挑战：CPU 为第 $N$ 轮做调度时，第 $N-1$ 轮的真实接受长度与最新 confidence 仍在 GPU 上计算、尚未回传 CPU。为了不重新引入阻塞等待，同时保证 token 位置、KV 缓存与验证长度绝不出错，DeepInfer 将单轮验证拆解为**依赖不同时点信息的三次递进决策**：

![DeepInfer DSpark 的 CPU 总预算、GPU 验证分配与目标模型真实接受，以及异步状态修正](/assets/images/posts/deepinfer-inference-design-mechanism.png)

1. **CPU 确定总 Query 预算（基于滞后历史）**：在第 $N$ 轮，CPU 依据 $N-2$ 轮已回写的接受率预测确定本轮总验证预算。引擎通过对比每条请求的 `schedule_cnt`（调度次数）与 `process_cnt`（结果处理次数）精确判定在途状态：两者相等说明最近结果已回写，相差 1 说明仍有一轮在途，由此准确选取 `accept_rates` 或 `prev_accept_rates`。
2. **GPU 修正各请求验证长度与 KV 位置（基于设备内最新状态）**：当新旧 batch 存在重叠请求时，`Worker._correct_seqlens_qk` 通过当前请求到上轮请求的 `remap` 索引，直接读取仍驻留在 GPU 上的较新结果。CUDA 内核读取原始 confidence 自行完成前缀累乘并按收益排序，将 CPU 既定的总验证额度分配给各请求，写出修正后的 `seqlens_q`；对于新进入 batch 的请求，`remap` 显式标记无历史，杜绝串用旧槽位数据。同时，KV 长度严格依据**上轮真实接受的 token 数**修正（绝不以置信预测代替真实推进），修正后的 query 长度回写至 pinned CPU buffer 并在更新采样元数据前完成必要同步。
3. **目标模型与采样器确定真实接受**：`Sampler._verification` 应用结构化输出 mask 后执行最终验证；若 grammar matcher 曾随候选草稿前探，被拒绝的草稿必须触发 matcher 状态回退。

在 `Worker.execute_model_step` 中，这种交错执行体现为精确的提交时序：

```text
1. 准备本轮输入，并在 GPU 侧执行 _correct_seqlens_qk 修正 Query 与 KV 长度
        │
        ▼
2. Launch 当前轮 Main Forward（立即下发 GPU，抢占计算流水线）
        │
        ▼
3. CPU 处理 prev_step_state（等待并整理上一轮旧采样结果，与当前 Forward 重叠）
        │
        ▼
4. 更新当前轮采样元数据 ──► Launch 当前轮 Sample
        │
        ▼
5. 保存 curr_step_state 供下一轮处理（离线任务结束前调用 flush_inflight_reqs 收尾）
```

与之配套的是严格的内存所有权约定：底层输出指针由内存池跨轮复用，上层离线入口必须在回收前执行 `clone`，再按 request ID 汇总恢复输入顺序。横向对比可见，SGLang 的 overlap loop 采用相同的“先提交当前 forward、再处理上一批、后触发采样”交错结构，并在槽位复用时通过 `FutureMap` 与 `req_generation` 校验历史归属，与 DeepInfer 的 `remap` / 计数器机制解决的是同一类跨轮状态身份问题。

## 五、YoCo 有限重放：截断跨层滑窗依赖与布局压缩

前述三项优化主要针对 Decode 阶段；面对长上下文输入，DeepInfer 利用 `DeepSeek-V4.1` 的跨层 encoder / decoder 结构优化 Prefill 开销。这里必须区分两组概念：**encoder / decoder** 是模型内部的层组划分，**prefill / decode** 是请求运行的生命周期阶段——在 prefill 阶段，decoder 层组同样需要运行以构建后续生成所需的 KV 状态。

在 V4.1 中，缓存分为两类：**block KV**（由最后一组 encoder 隐藏状态跨层投影生成，可复用的全局索引信息）与 **SWA KV**（decoder 各层局部滑动窗口注意力所需状态）。如果试图精确重建 20 层 decoder 末尾的 SWA KV，会出现严重的**跨层感受野向前展开**：设逻辑滑窗为 128（含当前位置），第 2 层位置 $i$ 依赖第 1 层的 $[i-127, i]$，而第 1 层位置 $i-127$ 又依赖更前一层的 $[i-254, i-127]$。20 层叠加后，官方 Q&A 给出的精确重建范围扩展至末尾 **2,560 个 token**。

**SWA Bounded Replay（有限重放）** 通过主动切断区间外的滑窗依赖来打破这一膨胀：设定重放起点 $s$，位置 $i$ 的 query 仅访问 $[\max(s, i-127), i]$ 范围内的 key，从而以有限后缀近似重建 decoder 的 SWA KV，而跨层 block KV 仍由 encoder 完整投影保留。此外，官方生产设计还将同一机制用于前缀缓存部分命中场景：当 block 前缀缓存命中而 SWA 状态缺失时，仅回退一个 block 重建近尾 SWA，已命中的 block KV 直接复用。

### 1. Mask 与 Compact 的双实现及回退余量

如果仅通过 attention mask 屏蔽重放区间外的计算，后续层仍会为完整序列搬运大量无效隐状态。DeepInfer 在 `prepare_tensor_input_v4.cpp::update_yoco_prompt_v4` 中同时提供 `mask`（保留完整布局、置空区间外可见性）与 `compact`（物理裁减 query 行）两种等价语义模式：

```text
Encoder 层组 (Producer) ──► 完整序列执行，保留 full hidden state
        │
        ├──► [Full KV 支路] attn.py::_store_yoco_full_kv ──► 完整投影更新 main / index block KV
        │
        └──► [Consumer 压缩边界 (n_prefill_layer)]
             compact_yoco_boundary 按保留索引 gather hidden / residual / 候选索引
             get_consumer_view 更新 query 总量与位置，重建 attention 索引
                   │
                   ▼
             Decoder 层组 (Consumer) ──► 仅在截断后的有限尾窗上执行计算与 SWA 重建
```

这里有三个精密的架构约束：
- **Producer / Consumer 与 KV-source 解耦**：producer/consumer 划分的是完整 query 与压缩 query 边界；KV-source 界定哪一层负责生成供后续层复用的 KV。当前代码要求首个 consumer 的 KV 来源不能跨越该压缩边界。
- **CP 并行下的重分布**：启用上下文并行时，原序列均匀切分在各 rank 上；在边界截断后必须跨 CP 组收集各 rank 保留行并按新布局重新切分，少算 query 需权衡重分布通信成本。
- **128 / 134 / 140 参数的物理含义**：`128` 是逻辑滑窗长度；`134` 对应窗口加草稿回退余量的存储或命中边界；README 推荐 compact 模式设置 `DEEPINFER_YOCO_PREFILL_KEEP_TOKENS=140`，因为投机解码一旦拒绝草稿会将状态向后回退，保留长度必须严格大于 128 以覆盖窗口加最大回退范围。

为了保证物理压缩不引入索引错误，官方 `examples/yoco/yoco_equiv.py`（配套《YoCo mask/compact equivalence verification》）分两层检验等价性：**L1** 不加载权重，逐项核对 mask 与 compact 的 SWA pivots、可见 key、存储槽位与压缩 key 范围元数据；**L2** 加载 V4.1 YoCo checkpoint，在固定 teacher-forcing 轨迹上逐位对比 logprob、top-K 及滞后一轮的 MTP confidence。需要注意的是，L1/L2 验证的是 compact 对 mask 截断语义的忠实实现，而截断本身相对完整重算的近似误差，仍需在业务任务质量基准上独立评估。

横向对照来看，前缀缓存（vLLM 的块 hash Prefix Cache、SGLang 的 RadixAttention 与多级 HiCache）解决的是“历史块如何定位与复用”，而 bounded replay 解决的是“复用 block KV 后如何低成本重建局部 SWA 状态”。目前 vLLM 主线（`CacheConfig.swa_bounded_replay`，依赖 Model Runner V2）与 SGLang（`deepseek_v4.py`）均已针对 V4.1 实现了从最后 KV-source 层切入有限尾窗的路径，三者的深入对比需对齐重放窗口与同条件质量评测。

## 六、吞吐记账口径与三套推理系统的选型边界

在解读推理引擎公开数据时，必须区分三种计数起点不同的吞吐指标：

1. **满接受换算吞吐（Full-Acceptance Accounting）**：DeepInfer `examples/benchmark.py::measure_decode` 测得干净时间窗内的真实执行频率 `avg_SPS`（steps/s），打印吞吐时按请求数、CP 规模与 `1 + nextn`（默认 `nextn=5` 即每步记 6 token）换算。即使开启了变长验证，固定版本的打印公式仍乘 `1 + nextn`，反映的是满接受口径下的硬件执行上限。
2. **参数化接受率曲线**：`examples/sweep/plot_pareto.py` 使用外部传入的假设接受率构造 $\tau = 1 + \text{nextn} \times \text{draft\_acceptance}$（默认 1）进行曲线变换，并不针对变长验证自动统计真实输出。
3. **业务有效吞吐**：单位时间内系统向用户交付的真实新增 token 数，必须连同验证长度分布、接受长度分布、TTFT 与 TPOT 一起记录。

官方 README 中的 Prefill 图（4 张 SM100）与 Decode 图（64 张 SM100）均运行在单一 scale-up 域内，提供的是特定硬件与模型条件下的参考基线。将三套系统收敛到架构决策层面，可以按以下三个核心维度对照选型：

| 架构决策维度 | DeepInfer（提交 `9bd9cf24`） | vLLM（开发主线 `fc9b7e6`） | SGLang（开发主线 `780a5b1`） |
| --- | --- | --- | --- |
| **系统集成起点** | 聚焦 V4.1-Flash 离线核心引擎；在线分布式 KV、P/D 拆分与跨副本路由需外接 | 离线 API 与完整在线服务；提供实验性 KV connector 与 P/D 接入路径 | 离线 Engine 与在线 API；已具备 P/D 传输与 router 编排接法 |
| **动态投机验证闭环** | 置信前缀累乘 + 启动 profile 缓存 + 运行时修正 + ZOS GPU 侧异步重分配 | 兼有批量查表与每请求 Adaptive Verification（启动 profile，受 graph/backend/并行约束） | 兼有 EAGLE 档位自适应与 DSpark 每请求 planner（依赖外部 SPS 表，缺表退化为全验证） |
| **缓存复用与状态重建** | block KV 与 SWA 解耦；YoCo producer/consumer 物理压缩与 full KV 双路径 | 块 hash Prefix Cache + V4.1 MRv2 有限 SWA 重放 | RadixAttention / HiCache + V4 模型路径 decoder 有限尾窗 |

### 工程评估与受控对照路径

若团队计划评估 DeepInfer 或在三套引擎间做迁移决策，建议按四步受控验证推进：

1. **基线边界核查**：先核对目标模型（V4.1-Flash）、硬件（SM100 / Ascend 950）及缺失的外层服务组件集成成本；同时检查跨功能交叉支持——单点功能存在不代表 MoE、特定 attention backend、DSpark、P/D 分离与确定性模式能在同一分支同时生效。
2. **分层回归测试**：用 `offline_inference.py` 验证基础生成与采样，用 `test_eplb_policy.py` 校验映射不变量并实测权重搬移耗时，用 `examples/yoco/README.md` 的 L1/L2 校验区分索引实现与算法截断误差。
3. **控制变量消融**：利用官方开关逐项对比真实有效吞吐与质量——`DEEPINFER_ENABLE_MTP_VARLEN`（1/0 开关变长验证）、`DEEPINFER_USE_NEXTN_DECODE`（控制最大草稿数）、`DEEPINFER_YOCO_PREFILL_TRUNCATION_MODE`（`off`/`mask`/`compact`）与 `DEEPINFER_YOCO_PREFILL_KEEP_TOKENS=140`。
4. **严格确定性对照**：在 NVIDIA 硬件上做可复现回归时，需同时开启 batch-invariant 模式、关闭 `MTP_VARLEN` 并为每条序列指定固定 `seq_seed`——随机种子约束采样过程，批不变模式稳定跨批数值路径，二者各司其职（跨硬件或跨版本逐位一致不在保证范围内）。

从 Wide EP 的跨卡批量聚合、DSpark 的置信—耗时预算平衡、ZOS 的跨轮异步状态修正到 YoCo 的边界计算裁减，现代 MoE 推理引擎的每一项省算优化，都以精确维护请求身份、缓存边界与采样语义为前提。在同等硬件、模型、负载与质量红线下核对真实有效产出与运维复杂度，才能做出稳健的引擎选型。

## 主要参考资料

- DeepInfer，提交 `9bd9cf243fc53ef9afbf8f04d391d989117d6ab9`：README、引擎与调度源码、EPLB、DSpark 和 YoCo 实现。
- DeepSeek V4.1 Flash Inference Deployment Q&A，`doc/inference_deployment_qa.md`：Expert-parallel load balancing、Speculative decoding、Asynchronous scheduling、KV cache hits and recomputation 小节。
- DeepInfer `examples/README.md`、`examples/benchmark.py`、`examples/sweep/plot_pareto.py`：离线回归入口、满接受记账与绘图换算。
- YoCo mask/compact equivalence verification，`examples/yoco/README.md`：L1 metadata、L2 end-to-end output 与 Notes and limitations。
- vLLM，开发主线 `fc9b7e6`：Expert Parallel Deployment、Dynamic Speculative Decoding、Adaptive Verification、Prefix Caching 及 CacheConfig。
- SGLang，开发主线 `780a5b1`：Expert Parallelism、Adaptive Speculative Decoding、HiCache Design 与 DSpark、DeepSeek V4 源码。
