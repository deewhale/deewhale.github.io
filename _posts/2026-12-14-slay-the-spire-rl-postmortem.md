---
layout: post
title: "从 AlphaZero Lite 到 PPO：一次《杀戮尖塔》强化学习项目的失败复盘"
description: "以自己的 ml-demos V8 为主线，对照 AlphaDefect 和 SpireNet，沿模拟器、状态与动作编码、战斗策略、奖励、双时间尺度信用分配及训练数据工程追溯失败原因，并给出可以逐项证伪的重构实验。"
date: 2026-12-14 00:00:00 +0800
display_date: 2026-12-14
last_modified_at: 2026-12-14 00:00:00 +0800
categories: [模型与推理, AI 工程]
tags: [强化学习, PPO, 游戏 AI, 状态编码, 训练环境, 项目复盘]
---

年初做 [ml-demos](https://github.com/deewhale/ml-demos) 时，我想解决一个很具体的问题：能不能用深度强化学习训练出一个真正理解《杀戮尖塔》的 Agent，而不是把人类玩家的选卡攻略和出牌规则写成程序？

从 DQN、PPO + Transformer 到战斗搜索、行为克隆，再回到 PPO，项目一路迭代到 V8。期间修过模拟器、重写过奖励、实现过统一效果编码，也做过自动训练和评估。最后虽然在一幕和二幕取得过阶段性进展，但并没有实现稳定通关。11 月公开的 [AlphaDefect](https://github.com/hmty-CHEN/AlphaDefect-Public) 和 [SpireNet](https://github.com/YuuLuo/spirenet) 提供了一个很好的复盘机会：它们在《杀戮尖塔 2》的最高常规难度下实现了高胜率，核心优化算法却依然是 PPO。

这篇文章不是要证明 PPO 比搜索更强，也不是重新写一份技术选型清单。真正要追问的是：为什么自己的 PPO 训练了很多轮，却始终没能建立有效的学习闭环？如果把问题重新做一遍，哪些东西应该首先验证，哪些复杂设计其实可以不做？

本文以 ml-demos 的 [dev 源码快照](https://github.com/deewhale/ml-demos/tree/07caca73a647508fafce695a24a98b96446dda48)、历史训练日志及诊断记录为依据；对照项目采用 AlphaDefect 论文 v1、SpireNet v2.1 的公开资料。源码能确认的实现行为、当时日志记录的现象以及本文提出的因果假设会分别说明。没有重新运行模型或复现实验，文中不把推断当作已经测出的提升幅度。

## 一、先还原项目：我们到底训练了什么？

《杀戮尖塔》不是一个单纯的出牌问题。一次完整游戏同时包含牌组构建、路线规划、资源管理与回合内战斗。选择一张牌的收益可能要在数十层之后才能兑现；同一张牌在不同牌组和不同敌人面前也可能有完全不同的价值。

### 1. 从纯 RL 到 AlphaZero Lite，再回到 RL

[早期 V8 设计文档](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/docs/archive/v8_alphazero_lite_design.md) 保留了此前几次迭代的背景。表中的早期结果是历史记录，不代表经过当前引擎重新验收的有效成绩。

| 版本 | 当时的技术路线 | 主要问题与下一步 |
| --- | --- | --- |
| V3 | DQN | 早期楼层平台期，尝试换用更适合策略学习的算法 |
| V4 | PPO + Transformer | 未观察到预期收益，开始怀疑纯 RL 的样本效率 |
| V5 | TurnSolver + Agent | 通过搜索降低战斗复杂度，保留上层学习 |
| V6 | 统一效果编码 + PPO | 增加卡牌、遗物等机制特征，仍未稳定通关 |
| V7 | 搜索 + 人工评估 | 人工知识占据主要决策地位 |
| V8 早期 | AlphaZero Lite 草案、教师示范与 BC | 计划用学习到的 policy/value 辅助搜索，监督路线后被归档 |
| V8 RL | Set Encoder + Pointer Policy + PPO | 先学习战略决策，战斗交给固定 Solver |
| V8 后期 | Lightspeed + live combat + PPO | 战斗逐动作进入轨迹，但仍使用原有的编码和信用分配框架 |

这里的 AlphaZero Lite 是项目内部的设计名称，并非标准 AlphaZero 算法的实现或某个已验证的外部框架。2026 年 4 月的方案明确不做 MCTS 自博弈策略改进，主要设想是教师示范、策略/价值监督与搜索结合。实际现役 V8 则重新采用了 PPO。

### 2. 两个阶段的真实架构

V8 主线最初将宏观战略和微观战斗拆成两个决策系统：

```text
                         Game Backend
                StSRLSolver → sts_lightspeed
                            │
                V8Env / 状态抽取 / 合法动作
                            │
                ┌───────────┴───────────┐
                │                       │
         战斗外（Meta）             战斗内（Combat）
         选卡 / 路线 / 商店          出牌 / 目标 / 结束回合
                │                       │
     Set Encoder + Pointer Net      固定搜索 Solver
                │                       │
                └───────────┬───────────┘
                            ▼
                 战斗结果 / 楼层 / 通关奖励
                            │
                    PPO 更新 Meta 策略
```

这不是最终代码的唯一执行方式。[v8/env.py](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/env.py#L326-L334) 提供了 `V8_LIVE_COMBAT` 开关。默认仍保留黑盒战斗；使用支持实时战斗接口的 Lightspeed 后端并启用开关时，环境会在每个战斗决策点停下来，模型选择合法动作，动作及其反馈一同写入 rollout。战斗策略和战略策略由同一个 V8Model 的不同动作 head 决策，共享状态表示和标量 Value Head。

这个区别很重要：不能把早期固定 Solver 的能力上限，直接当作后期端到端 RL 失败的解释。

### 3. 历史成绩与证据边界

| 时间 / 阶段 | 记录结果 | 如何解读 |
| --- | --- | --- |
| 5 月中旬 legacy 引擎 | 30 seed 一度录得 13/30 通关（约 43%） | 后来发现模拟器漏洞，不能作为可信通关基线 |
| 5 月 29 日诊断 | 约 4,900 局训练仍未通关，策略熵曾从 0.71 降至约 0.02 | 当时的奖励错配和探索退化有日志证据 |
| 6 月 8 日 Lightspeed 黑盒战斗阶段 | ep8608；96 seed 采纳复测一幕约 99%、二幕 42.71%、通关 0、平均楼层约 35 | 阶段性最佳记录；另有一次复核出现 6/96 通关，不应当作稳定成绩 |
| 6 月 17 日 live combat 阶段 | ep42000；一幕约 44%，极少通过二幕，文档记录通关为 0 | 更困难的学习任务；与上一行不是控制变量下的 A/B 对照 |

来源：[训练日志](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/docs/v8_training_log.md)、[6 月 8 日状态记录](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/CLAUDE.md#L176-L188)、[6 月 17 日全链路归因](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/docs/v8_holistic_attribution_2026-06-17.md)。这些是仓库记录的阶段结果，不是本文重新执行 checkpoint 得出的数字。

6 月 17 日记录尤其值得关注：对 12 局死亡对局逐决策回放，观察到 11 局没有形成 power/scaling 体系、营火全部选择休息、7 局带着零升级的牌组进入 Boss，药水观测一直为空。它说明问题已不只是「搜索器太弱」。但这 12 局是失败样本而非随机抽取的全量评测，且文档对营火次数的统计有一处 25 与 26 的差异，因此这里只引用一致的行为事实，不把它当作总体发生率。

## 二、AlphaDefect 与 SpireNet 做对了什么？

### 1. AlphaDefect：把学习放在决策主路径上

AlphaDefect 的 [原始论文](https://arxiv.org/html/2611.31076v1) 给出了比较完整的训练、消融及评估记录。其关键做法是让同一个网络学习整局游戏的决策：战斗内外分别建立动作和价值 head，再根据两种时间尺度构造优势估计。输入是带身份、类别、区域、归属及数值信息的实体记录，关键实体通过 Transformer 交互，候选动作引用实际参与动作的实体。

它的搜索是在训练出具有独立决策能力的网络之后，对部分高价值战斗做额外策略改进；而不是先用一个固定战斗策略替代神经网络，再期望选卡模型可以学到整个游戏的最优行为。

论文表 4 的独立种子复测中，Ironclad 贪心策略胜率为 66.5%（v0.113.1），Defect 为 77.8%（v0.111.0）。搜索在若干角色上还能提供额外收益，但也增加推理开销。这里应当把无搜索的网络能力与搜索附加能力分别衡量。

### 2. SpireNet：把训练系统做成高吞吐的在线数据工厂

SpireNet 的公开 [README](https://github.com/YuuLuo/spirenet/tree/v2.1) 和 [训练记录](https://github.com/YuuLuo/spirenet/blob/main/docs/TRAINING.md) 披露了从小型策略网络到大模型的训练过程。4M 级模型（宽度 224、4 层）先建立基本能力，随后通过 kickstart distillation 迁移到 19M 级模型（宽度 384、8 层）继续 PPO。模型保留实体关联的候选动作，使用分布式价值预测及辅助任务；训练系统将环境进程、批量推理、策略更新分离，并包含难度课程、战略探索、失败种子重采样等机制。

v2.1 在游戏 v0.114.0、A10、无推理时搜索的公开结果如下：

| 角色 | 胜率 | 评估样本 |
| --- | ---: | --- |
| Ironclad | 87.60% | 1752/2000，Dev + Blind |
| Silent | 89.86% | 8986/10000，独立复测 |
| Defect | 90.40% | 1808/2000，Dev + Blind |
| Regent | 86.80% | 868/1000，Dev |
| Necrobinder | 81.65% | 1633/2000，Dev + Blind |
| Fool | 72.60% | 1452/2000，Dev + Blind |

不同角色评估集并不完全相同。Dev 用于监控训练，Blind 与 Dev 不重叠，但也不等同于永远未被查看的最终测试集。更不能把初代的 A0 与二代 A10 胜率直接相减，得出某个架构提高了多少百分点。

### 3. 将差异放在同一条执行链路上

| 系统层 | ml-demos V8 | AlphaDefect | SpireNet |
| --- | --- | --- | --- |
| 环境 | 第三方重实现；后迁移 Lightspeed | 原游戏规则的 headless host | 原游戏规则的 headless host |
| 观测 | 集合聚合、机制特征、标量、地图 | 实体编码、上下文交互、确定性后果 | 实体编码、上下文交互、公开规则预计算 |
| 动作 | 变长候选 Pointer；旧期固定战斗搜索 | 战斗与战略均学习 | 战斗与战略均学习 |
| Value | 单标量、共享状态向量 | 分阶段价值与辅助预测 | 价值分布与辅助预测 |
| 优势估计 | 全决策序列标准 GAE | 战斗/非战斗两种时间尺度 | Macro/Micro GAE |
| 采样 | 主要完整局；现役引擎入口串行 | 完整局 + 战斗专项 | 并行局、课程与难例等 |
| 搜索角色 | 早期替代战斗策略；后期可关闭 | 强策略之上的可选改进 | 正式评估无搜索，部分训练路线使用搜索标签 |
| 评估 | 小规模固定种子、自动选 checkpoint | 配对种子、消融、独立复测 | Dev/Blind 面板、发布权重与逐局评估 |

三个项目的算法名称相似，却没有在解决同一个工程问题：优化器只能利用送到它手上的经验、观测和目标，无法补全被环境或编码层删除的信息。

## 三、P0：训练环境的正确性优先于算法选型

强化学习的环境既是状态转移函数，也是在线训练数据的生产者。把游戏建模为 MDP 时，转移概率是 P(s' | s, a)。模拟器和真实游戏的 P 不一致，即使梯度计算完全正确，最终学到的也可能是另一个任务的最优策略。

自己的训练日志记载过 Neow's Lament 的计数回写问题、部分开战效果缺失、事件处理循环卡死。历史 checkpoint 取得的通关结果因此失去可信度。后来才建立卡牌、遗物、怪物三类跨后端验收工具，并切换 Lightspeed。这一步挽救了后续实验的基础，但代价是前期的大量训练和架构判断都需要重新审视。

AlphaDefect 论文第 4 节还记载了一个极有参考价值的反例：他们自研的 Rust 战斗模拟器比原游戏快 30–50 倍，随机牌组上的单步一致率达到 98–99%，但真实三幕 Boss 局面几乎从第一步便出现偏离，因此放弃用它采集训练数据。论文附录 F 另有经过逐帧对齐的第三方模拟器训练实验，说明重实现本身并不是死路，关键是可信性。

即便假设单步出错相互独立（真实情况通常不是），99% 的一致率经过 100 步后，全轨迹不出现差异的概率也只有 0.99^100 ≈ 36.6%。因此只做随机卡牌单测或检查游戏能否跑完，并不足以证明模拟器适合训练。

环境验收应分成四层：

| 验收层 | 测试对象 | 不通过时的处理 |
| --- | --- | --- |
| 规则 | 升级、费用、伤害、格挡、状态叠加、遗物和药水 | 定位规则差异，修复后回归 |
| 转移 | 同一快照下的合法动作及执行后状态 | 保存首个分歧快照与动作，禁止继续污染训练 |
| 轨迹 | 精英、Boss、多阶段事件、完整局重放 | 比较每次可观测决策边界，定位长链路漂移 |
| 信息 | 隐藏抽牌顺序、未来随机数、未揭示事件 | 改变不可观测状态，检查 Actor 输入是否保持不变 |

最后一层不是单纯的正确性测试。《杀戮尖塔》严格来说存在部分可观测性：策略应该看到已知牌堆内容、可见敌人意图等公开信息，却不能读取尚未揭示的抽牌顺序。搜索也不能把真实随机数种子当作先知。SpireNet 对这一点建立了专门的 leak tests；AlphaDefect 则把特权信息限制在训练阶段的价值预测侧，并讨论其可能带来的偏差。

另外，项目曾将死循环、超出战斗回合上限等情况按失败处理。这里应该区分两类样本：真实策略拖延导致的合法失败与引擎/传输故障。前者可以根据预先定义的任务规则给予反馈；后者不能不加区分地记成玩家死亡，否则 Critic 将错误学习基础设施故障的概率。

## 四、P0：状态和动作建模，不是给网络多塞几个特征

### 1. Mean Pooling 为什么能跑通，却未必能学会复杂组合？

在 [v8/model.py](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/model.py#L523-L613) 中，当前模型为完整牌组、遗物、药水分别构造 embedding，经 MLP 投影与平均聚合后，与地图、数值特征、五维牌组评分及阶段信息拼接。对于只做战斗外决策的原始 V8，这是一种轻量且合理的起点。

```text
deck_vec = mean(f(card_i, upgraded_i, mechanism_i))
state_vec = MLP(concat(deck_vec, relic_vec, potion_vec,
                       map_vec, numeric_vec, deck_strength, phase))
```

问题在于所有卡牌先被独立处理，再被压缩为固定维度向量。假设牌组 A 是 3 张攻击和 3 张防御，牌组 B 是对应的 6 张攻击和 6 张防御，两者在同样的单卡表示下平均池化结果完全一致。五维总和评分能够补充部分数量信息，却不保证恢复精确的数量、升级分布、关键卡出现概率以及组合结构。

以「腐化 + 黑暗之拥 + 无惧疼痛」为例：技能零费并消耗、消耗触发抽牌、消耗触发格挡，三者联动改变了每张技能的价值。单卡 embedding 再平均不等于无法学习协同，但它要求模型从压缩后的集合统计量中重建交互关系。相比之下，保留关键实体再做 Attention，能够直接根据其他实体和当前局面生成上下文化表示。

也不能反过来认为所有东西都要完整地送进 Transformer。AlphaDefect 对牌堆等对象仍使用局部平均聚合，只是同时记录数量并将摘要送入后续交互层。真正的设计问题是：哪些信息可以无害压缩，哪些关系必须保留到决策时再计算。

### 2. 真实战斗路径还有一个更具体的实现缺口

切换实时战斗之后，V8State 已经声明手牌、抽牌堆、弃牌堆、消耗堆等字段，但不能把 schema 里存在字段误认为训练真的使用了它。

源码链路如下：

```text
LightspeedBackend.get_combat_state()
    构造手牌名称/机制、敌人血量/意图、能量等
        │
        ▼
V8Model._encode_single_state()
    完整牌组 / 遗物 / 药水 / 地图 / 标量 / 阶段
    不读取当前手牌、各牌堆、敌人列表来构造全局战斗表示
        │
        ├── _combat_pointer_forward()
        │     action type / 卡牌 identity / 机制 / 目标数值
        │     dot(action_key, state_query) → action logits
        │
        └── value_head(state_vec) → scalar V
```

依据：[后端状态提取](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/backends/lightspeed_backend.py#L535-L596)、[战斗动作评分](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/model.py#L729-L795)、[主 forward](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/model.py#L838-L871)。

这里不仅是模型容量的问题，还是信息通路的问题。主状态编码没有把敌人整体威胁、当前手牌组合和牌堆状态送入共享 query；动作编码虽包含目标敌人的少量特征，但无目标的防御或结束回合动作无法通过这一路获得全局敌人攻击总量。甚至 Value Head 完全不读取候选动作表示。

考虑两个教学用战斗状态：玩家剩 30 HP、2 点能量，牌组、地图及其他已编码标量一致。一个敌人本回合准备攻击，另一个局面敌人准备增益；两边均可打出防御。合理的防御价值会因意图改变，但如果状态 query 和该无目标动作的 key 完全相同，防御动作的原始 logit 必然相同。其他候选的 logit 变化可能间接改变 softmax 概率，但它不能替代动作自身所缺失的上下文。对于完全相同 state_vec 的两个真实局面，标量 Critic 更是只能输出同一个值。

这种表示混叠（state aliasing）不是训练久一点就能自动消失的。首先要补通观测，再讨论网络规模和更复杂的价值函数。

### 3. 动作空间和实体身份同样重要

V8 已经采用了比固定类别分类器更合理的变长动作空间：根据当前游戏阶段列出合法动作，再对候选逐个打分。这个思路应当保留。但候选不能只靠字符串索引表示。

5 月 29 日的诊断记录了 NEOW 祝福的历史问题：用 choice index 而非实际内容表示祝福，相同的索引在不同游戏中具有不同含义，模型在采样中倾向固定选择同一位置。当前 [action_space.py](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/action_space.py#L280-L322) 已尝试从 runner 提取祝福语义，需保留这类修复并检查 fallback。当前模型对字符串使用有限哈希词表，也存在不同名称映射到同一索引的风险；碰撞数量及实际影响还需统计。

建议将动作表示为结构化记录：

```text
Action {
  kind, source_entity_id, target_entity_id,
  option_entity_id, cost, legality, deterministic_effects
}
logit(a) = MLP(global_context, source_context, target_context, action_features)
```

环境负责生成候选并执行，网络负责选择。实体 ID 必须在同一帧中稳定；训练时旧 action、旧 logprob 与新 forward 的候选索引必须保持语义一致。合法动作 mask、空候选、随机置换候选顺序、重复卡牌不同费用等应当有专项测试。

药水就是最直接的反例。6 月 17 日的历史轨迹没有任何药水使用；本次审读也发现 [LightspeedBackend 的基础状态](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/backends/lightspeed_backend.py#L334) 把 potions 填成空列表。实时动作依赖底层 get_battle_actions 的输出，是否覆盖所有药水行为还应通过受控快照验证。模型不知道自己有一瓶药水、或者环境不提供可执行使用动作，就不能指望靠提升 reward 学会使用它。

AlphaDefect 对观测进行了受控消融：Ironclad 从相同训练分叉点继续训练，到 0.74B 决策时，删除实体身份的分支在 1000 个测试种子上没有一次通关，而控制组为 57.3%；删除引擎预计算的动作后果信息，胜率下降 8.3 个百分点。这个实验不能直接证明自己的 Mean Pooling 换成 Transformer 就能提升多少，却有力说明了身份和客观机制信息对学习的重要性。[论文 §3.3，表 5](https://arxiv.org/html/2611.31076v1#S3.SS3)

## 五、P0：为什么固定 Solver 会让战略模型学偏？

早期把战斗交给 Solver 的理由并不荒谬：长序列逐动作学习昂贵，先用搜索得到一个可以玩的战斗模块，能够缩短 RL 轨迹、降低冷启动门槛。

然而固定战斗器把训练目标变成了「给这个 Solver 配一套最适合它执行的牌」，而不再是「在所有可学习战斗策略下寻找最优战略」。

```text
固定战斗器：max_θ J(π_meta,θ, π_combat,fixed)
联合学习：  max_θ,φ J(π_meta,θ, π_combat,φ)
```

如果 Solver 不善于控制腐化体系的启动时机、消耗和过牌，那么战略模型拿了相关卡牌后可能反复得到坏回报，逐渐将本来有潜力的牌组排除在探索空间之外。反过来，若战斗器已经覆盖了足够多的牌组和战斗类型，这种分层方案仍然可以有效，不能仅凭固定策略这个属性就判定失败。

项目历史还有一个典型误诊。5 月 29 日的 [诊断报告](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/docs/v8_rl_diagnosis_2026-05-29.md) 曾发现搜索叶子评估混入了未训练的随机网络，初步将异常战斗耗时归咎于此。随后隔离实验发现随机桩的真实影响较小，所谓 24–50 回合也主要是日志把动作数当作回合数。报告顶部已经明确更正。复盘时必须保留这次反证：一个确实存在的代码 bug，并不一定是当时最主要的性能瓶颈。

到 6 月后期，live combat 已经进入学习闭环，仍然没有通关。这进一步说明将战斗改成 RL 是去除限制的一步，不是充分条件。此时应当验证编码、奖励和信用分配是否支持战斗学习，而不是简单把失败归咎于 PPO 或继续增加搜索预算。

搜索的合理位置有三种：冷启动教师、诊断上界（同一战斗快照比较可达到的结果）、训练好策略之后的推理增强。若要把搜索结果作为教师数据，必须同时验证教师自身的质量、动作合法性和隐藏信息边界，不能让学生继承不可实现的决策。

## 六、P0：奖励错误不是奖励不够多

自己的奖励设计有过两个方向相反的失败阶段。

第一阶段试图让模型少失血、少用回合、高效战斗。对固定 Solver 的战略模型而言，新增卡牌带来的战斗长度变化却可能被错误惩罚。日志记录过策略大量跳过选卡、熵持续下降、续训不断继承退化状态。动作数误作回合数还会放大这类惩罚。

第二阶段转而直接奖励牌组强度和伤害输出。按照 [reward.py 的历史记录](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/reward.py#L4-L38)，旧 strength_reward 一度约占总奖励的 73%，甚至出现死亡局累计获得 +485 的情况。模型会追求容易获得的代理分数，而未必追求通关。

当前 V8 移除了这一奖励，将牌组评分保留为输入特征，主要奖励为每层 +3、击败 Boss +25、完整通关 +100，另有较小的战斗和血量相关项以及若干默认关闭的实验开关。相比之下，AlphaDefect 完整局的奖励围绕游戏推进和最终胜利，不直接奖励遗物和升级；SpireNet 则保留较小的精英、血量等塑形信号。两者共同说明：并非所有稠密奖励都错误，关键是塑形信号是否仍服务于真实目标。

6 月 17 日诊断将「从不升级、缺少成长卡」解释成缺乏直接奖励，并开始尝试血量达标时升级 +1 的新方案。这里我会修正原来的归因：没有给升级动作即时奖励，不等于升级动作没有学习信号；只要它能增加未来胜率，且状态、探索、Critic 和 Advantage 都正常，策略就可以从未来回报中获得梯度。否则 AlphaDefect 也无法学习选卡和升级。

需要区分三个问题：

- **信号是否存在**：成功轨迹太少或长期信用传递不足，导致升级收益很难被观测；
- **信号是否可辨识**：模型无法识别升级候选的实际价值或当前牌组需求，导致不同决策混在一起；
- **信号是否被代理目标压制**：到 Boss 的血量、眼前战斗收益等短期回报可能压过长期成长。

只有在这些问题定位清楚以后，才能判断增加 SMITH 奖励是否合适。额外奖励有界只是减少被刷的机会，不保证不会改变最优策略；例如每次营火都奖励升级仍可能导致残血时的错误选择。

理论上，满足适当终态条件的 potential-based reward shaping 可以利用势函数差分保持原目标的最优策略不变：

```text
r'(s,a,s') = r(s,a,s') + γ Φ(s') − Φ(s)
```

这并不意味着任意牌组评分差分都安全。必须考虑相同折扣、终态势函数、跨层级时间尺度以及实现是否重复计奖。对个人项目，先建立极简奖励基线，再逐个引入有明确假设的塑形项，比持续修改人工评分更易归因。

## 七、P1：live combat 改变了时间尺度，旧 GAE 却没有改变

这是我认为架构迁移中最容易被忽视的算法问题。

[v8/trainer.py](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/trainer.py#L536-L577) 使用标准 GAE。对一条轨迹，TD 残差和 Advantage 的递推为：

```text
δ_t = r_t + γ V(s_(t+1)) · (1 − done_t) − V(s_t)
A_t = δ_t + γ λ · (1 − done_t) · A_(t+1)
```

默认 γ=0.99、λ=0.95 时，单个远期残差的直接贡献按 0.9405^n 衰减。隔 50 个决策步约剩 4.65%，隔 100 步约剩 0.217%。这不是说 Critic 不可能学习远期价值，而是说在价值模型尚不准确时，远期结果的直接优势校正很难跨越如此多的微观动作。

早期黑盒战斗中，一次上层动作可能包含整场战斗，PPO 只记录宏观决策点。开启实时战斗后，同样的一次选卡和下一次选路之间可能出现几十甚至上百个出牌动作，时间尺度已变了，但当前 Advantage 仍沿统一轨迹递推，并对所有阶段一起做标准化。战斗样本多时，也可能在共享 loss 和梯度中占据过大的权重。

AlphaDefect 以两种时间尺度处理这一问题，战斗侧沿具体动作序列估计优势，并在战斗或分段边界 bootstrap；宏观侧把中间战斗收益聚合到相邻战略决策之间，分别估计与标准化 Advantage。[论文 §2.3](https://arxiv.org/html/2611.31076v1#S2.SS3)

```text
真实轨迹：选卡 ─ 出牌 ─ 出牌 ─ 结束回合 ─ ... ─ 战斗结束 ─ 选路

Micro:           └──────── 战斗序列上的 GAE ────────┘
Macro:   选卡 ───── 聚合中间收益、宏观价值 bootstrap ─────► 选路
```

如果沿用微观折扣 γ 且要求保持原始逐动作折扣目标，对持续 k 步的宏观转移，可定义：

```text
R_j = Σ_(i=0..k−1) γ^i r_(τ_j+i)
δ_macro = R_j + γ^k V_macro(s_(τ_j+k)) − V_macro(s_τ_j)
```

若希望以战略决策而非每个微观动作作为折扣单位，则要明确这是另一种时间尺度和目标约定。AlphaDefect 的公开配置使用 γ=1，并按宏观决策聚合未折扣回报；不能在 γ<1 的实现里不加说明地照搬公式。

此外还要对训练目标做独立验收：真实终止置零 bootstrap，采样分段与时间截断保留合适的 value bootstrap；优势和 return 不跨越 episode；宏观与微观的损失权重、熵系数和有效样本量分别记录。只有当同样的模型、奖励与采样预算下双尺度设计改善战略学习，才能确认它对这个项目的实际价值。

## 八、P1：强化学习本质上还是数据工程

### 1. 我们的训练器已经实现了并行框架，但主线没有真正用起来

不能只凭文件名判断系统能力。[ParallelV8Env](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/parallel_env.py) 已经实现子进程环境，但是训练入口 [tools/v8_ppo_train.py](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/tools/v8_ppo_train.py#L975-L1003) 明确限制 Lightspeed 后端只能使用 n_envs=1，请求更多环境时会被重置为 1。

即便旧并行路径开启，[collect_rollout_batched](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/trainer.py#L273-L310) 仍然在循环内逐个环境执行模型 forward；[update](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/trainer.py#L652-L699) 又在每轮 PPO epoch 中逐个 step forward，累积 loss 后反传。

```python
# 对现有结构的简化示意，并非可直接运行的补丁
for epoch in range(num_epochs):
    losses = []
    for step in rollout:
        out = model(step.state, step.available_actions)
        losses.append(ppo_step_loss(out, step))
    torch.stack(losses).mean().backward()
```

大量 Python 循环、哈希与小 tensor 创建、设备调度可能让 GPU 等待 CPU；整批计算图在 backward 前驻留又容易提高激活内存峰值。项目使用 Apple Silicon MPS，不能直接假设 CUDA 专用优化可以移植，也没有本次实测的 profile，因此还不能量化哪段开销最大。

对照系统把环境、推理、Learner 拆开处理，并真正按 batch 执行网络。AlphaDefect 论文披露六个评估模型的训练共消耗约 142 亿决策（不含若干失败实验等额外成本）。SpireNet README 给出的训练机器配置为 4 张 RTX 5090、约 180 CPU 核心；小模型约 55–70k samples/s，大模型约 25k samples/s。这是资源投入与系统吞吐同时存在的差距，并非只换一个 PPO Trainer 就可以追平。

个人项目更应该重视单位算力产出的有效经验：

| 链路 | 首先记录的指标 | 优化方向 |
| --- | --- | --- |
| Env | env step 延迟分位数、失败率、各阶段吞吐 | 独立进程、规则与状态序列化优化 |
| Tokenizer | 编码时间、缓存命中、token/动作长度 | 缓存静态卡牌特征，批量构造动态张量 |
| Actor | batch size、前向时间、等待时间 | 多环境动态组批，按长度分桶 |
| Learner | samples/s、显存峰值、KL、clip fraction | mini-batch 更新、梯度累积、适度混合精度 |
| 队列 | backlog、policy version lag、丢弃比例 | 有界队列、权重发布与样本新鲜度控制 |
| Eval | 盲测成本、超时率、每百万决策胜率 | 解耦训练与评估，固定预算对照 |

异步 PPO 也不是任意旧数据都能使用。应记录采样时的策略版本和真实行为分布 logprob；如果额外混入探索动作，概率比分母必须对应混合后的实际采样分布。超过允许版本差的样本需要丢弃或采用经过验证的校正方案。个人设备可以先实现同步批量 PPO，等数据正确且推理吞吐成为瓶颈，再升级异步。

### 2. 全局训练最大的缺陷是后期样本太少

假设早期模型通过一幕的概率为 10%，通过二幕的条件概率也是 10%，那么 10,000 局完整游戏只能产生约 100 局进入三幕的经验。模型越不擅长后期游戏，越难采到用于改善后期能力的状态。

AlphaDefect 的专项战斗训练通过保存完整局中的玩家状态，再以新的随机结果重放困难战斗，提高了特定局面的采样机会。SpireNet 则结合难度课程和失败种子重采样，逐步扩大有效状态覆盖。

但要注意，AlphaDefect 后期去掉专项战斗的消融并未得到显著下降，不能把专项采样直接认定为其胜率的唯一原因。对于自己的长期零通关问题，更有价值的做法是将它作为独立实验：用真实局中保存的不同阶段快照，训练和评估固定牌组下的战斗能力，避免为了练习二幕 Boss 每次都重打整段前期。快照应按训练、验证、测试严格分组，不能把盲测失败轨迹导入训练池。

## 九、P1：实验体系应该用来证伪假设，而不是筛出最好看的 checkpoint

项目后期已经有自动迭代脚本、固定种子评估和 checkpoint 选择机制，这是值得保留的工程资产。但重复遍历熵系数、搜索预算、奖励系数，前提是这些参数确实控制当前瓶颈。即使某组参数产生更高回报，也不等于真实胜率变高。

例如早期「战斗回合数异常」被后续证实是指标统计错误；如果当时直接增加搜索深度或修改回合奖励，实际上是在优化错误的诊断对象。相同问题也发生在指标名称：历史记录曾有 beat_boss 指向整局胜利，而另一路评估中的 boss 指标指一幕胜利。两条曲线不能直接对齐。

一个新的评估体系至少要隔离三组种子：训练集用于采样；Dev 用于调参与选择 checkpoint；Blind 在实验方案冻结后使用。长期反复查看 Blind 时，它事实上也会变成 Dev，应留出新的最终测试集。

0/96 通关也不意味着真实概率严格等于零。在独立同分布的二项抽样假设下，96 次均失败对应的 95% Wilson 区间上限约为 3.85%；若种子是为调优反复使用的固定集合，这个区间也不能不加条件地推广到总体。对不同版本应使用配对种子、报告置信区间和逐局差异，并统计多次训练随机种子的波动，而不是用最好的一条训练曲线代表架构的效果。

我更关心以下三个能力诊断：

**战斗还是牌组？** 从同一批进入 Boss 前的牌组与资源快照出发，分别执行旧 Solver、当前网络和更强的参考搜索，使用相同合法信息及随机条件。若参考策略可以大量获胜而当前网络失败，优先修战斗执行；若多种策略都无法挽救，则优先排查战略和资源成长。全知搜索可以做诊断上界，但不能作为无特权的正式成绩。

**编码还是训练量？** 构造两个只改变敌人意图、牌堆数量、药水或关键联动状态的受控局面，检查 tokenizer、动作 logits、Value 的响应是否合理。若编码结果本来完全相同，先补数据通路，没必要等数万局验证它学不会。之后才用相同参数预算、相同决策数比较 Set Encoder 与 Entity Transformer。

**奖励还是探索？** 分别记录总回报构成、选卡/跳过/升级/休息分布、各阶段归一化熵、优势与胜负相关性。比较新奖励时从同一个未退化 checkpoint 分叉，同时保留 fresh start 对照，避免把已经塌缩的策略续训能力误当作新奖励的能力。

这与 AlphaDefect 对牌组构建瓶颈的研究也很契合：他们发现一些预先规定牌组流派或给牌组价值奖励的尝试没有取得收益；而用参考求解器复打失败的 Boss 局面，则提供了战斗执行可能仍有改善空间的直接证据。这样的因果诊断比「模型没拿好卡，所以奖励好卡」更可靠。

## 十、重新设计 V9：先把可学习性证明出来，再增加系统复杂度

如果重新开始，我会保留已有后端接口、游戏机制特征、合法动作枚举、回归测试、日志及 checkpoint 工具，不再把 V3–V8 的所有工作推倒重来。需要调整的是核心学习接口。

```text
Game Backend ── snapshot / replay / deterministic parity
        │
        ▼
Observation & Action Schema ── 公共信息隔离 / 结构化实体 / 版本
        │
        ▼
Entity Tokenizer ── 身份 / 数值 / 归属 / 牌堆 / 客观动作后果
        │
        ▼
Shared Entity Encoder（小模型起步）
        │
        ├── Combat Policy + Combat Critic
        └── Meta Policy   + Meta Critic
        │
        ▼
Rollout Actors ── 完整局 / 可复用战斗快照 / 行为概率 / 版本
        │
        ▼
PPO Learner ── Macro & Micro GAE / Batch / 独立诊断
        │
        ▼
Checkpoint + Evaluation ── 固定预算 / Dev / Blind / 消融
```

首版不需要完整复刻两个对照系统。先用小模型、可复现训练、同步 batch 和一个受控角色建立有效基线；牌组构建、战斗都能学习后，再决定是否引入分布式 Critic、蒸馏、异步采样和推理搜索。

下面这组实验是实际改造顺序。P0 是前置条件，不通过就不做后面的规模化训练；P1 是提升学习效率和定位瓶颈；P2 是建立稳定基线之后的增强。

| 实验 | 控制变量与操作 | 通过标准 / 失败后如何定位 |
| --- | --- | --- |
| E01 · P0 环境一致性 | 固定引擎版本；同快照同动作，逐步对齐真实规则 | 已知关键机制无未解释分歧，回放可复现；故障不得伪装成死亡 |
| E02 · P0 观测和动作完备 | 对敌人意图、格挡、牌堆、费用、药水做反事实快照；检查合法候选与 mask | 该变化的输入确实变化；不公开的信息不泄漏；每个合法候选能执行 |
| E03 · P0 独立战斗学习 | 冻结初始牌组；固定训练/留出战斗组；随机策略、旧 Solver、学习策略对照 | 网络相对随机基线有稳定进步；用 HP、胜率、异常率诊断，而非只看 reward |
| E04 · P0 定位战略/战斗瓶颈 | 同一局面交换旧 Solver 和当前网络，重采相同随机条件 | 得到配对差异及置信区间；若强参考也失败，排查牌组和资源 |
| E05 · P0 表达能力 | 相同环境、奖励、决策预算，完整特征的 Set Encoder 与 Entity Encoder 对照 | 观察战斗、Boss 和战略能力是否提高；同时记录实际吞吐与参数量 |
| E06 · P0 奖励消融 | 进度 + 通关基线，对照 HP、升级等单一塑形项 | 留出胜率不退化；奖励分解与行为不出现新的代理目标 |
| E07 · P1 信用分配 | 同模型同奖励，统一 GAE 对比双尺度 GAE | 宏观优势和选卡/资源决策的改善可在留出种子上复现 |
| E08 · P1 样本分布 | 完整局对照完整局 + 专项；保持总有效决策数相同 | 比较后期能力和全局胜率，确认专项训练不破坏完整局泛化 |
| E09 · P1 吞吐 | 对照串行、环境并行、真实批量 forward；先做 profiling | 相同策略快照及随机条件下语义一致；每秒有效决策与显存成本改善 |
| E10 · P2 扩容和搜索 | 小模型直接 PPO vs 蒸馏扩容；贪心 vs 限时搜索 | 独立盲测获得收益，且报告单位算力成本 |

具体阈值不在复盘时凭空指定：先由 E01–E03 产生可靠基线，再在各实验开始前冻结预算、最小期望改善量、重复次数及停止条件。每次实验应保存代码 commit、引擎/词表 hash、配置、训练/评测种子、checkpoint、累计环境决策、硬件与 wall time、原始评测输出。这样下一次复盘才能解释结果，而不只是解释设计意图。

## 十一、真正的反思：纯 RL 不可行，是当时证据能够支持的结论吗？

4 月的 AlphaZero Lite 草案明确写下了放弃纯 RL 的判断。现在回头看，早期 V3–V6 的失败证据受到环境、观测、动作、奖励、训练吞吐等多种因素干扰，无法单独证伪纯 RL。这是比某个模型模块选错更根本的问题：我把系统没有满足学习前提的失败，解释成了学习算法的能力上限。

还有一个反复发生的设计倾向：当模型没有学会某种行为，就试图通过专家打分或额外奖励把它教会；当奖励出现副作用，又撤掉它并寻找下一种人工指标。相比之下，两个对照项目更多地将游戏机制知识用于保证环境正确、描述实体、计算可确定的动作后果以及构造经验，而不是直接规定策略必须选什么。

最后，自己的项目和两个公开项目的算力、游戏版本、训练规模完全不同。无法根据这三个仓库判断个人设备最终一定能达到同等胜率，也不能准确分解某个因素贡献了多少胜率差距。但可以判断哪些条件根本没有被满足：错误的环境转移、未接通的资源、缺失的战斗上下文、变化了的信用时间尺度，以及没有真正 batch 化的训练主线。把这些问题先解决，比讨论换哪一个更高级的强化学习算法更重要。

强化学习项目不是将神经网络接到游戏上，然后等它自己学会玩。它是一个持续制造训练数据、分配反馈、更新策略、再检验策略是否真的变强的系统。复盘的价值在于识别整条闭环中哪些设计使学习变得可能，哪些设计却在不知不觉中阻止了学习。

## 参考资料与源码索引

- ml-demos：[dev 固定快照](https://github.com/deewhale/ml-demos/tree/07caca73a647508fafce695a24a98b96446dda48)、[AlphaZero Lite 历史方案](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/docs/archive/v8_alphazero_lite_design.md)、[V8 训练日志](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/docs/v8_training_log.md)、[5 月诊断及后续更正](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/docs/v8_rl_diagnosis_2026-05-29.md)、[6 月 live combat 归因](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/docs/v8_holistic_attribution_2026-06-17.md)。
- ml-demos 核心实现：[环境](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/env.py)、[模型](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/model.py)、[状态](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/state.py)、[动作](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/action_space.py)、[奖励](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/reward.py)、[训练器](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/trainer.py)、[Lightspeed 后端](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/v8/backends/lightspeed_backend.py)、[训练入口](https://github.com/deewhale/ml-demos/blob/07caca73a647508fafce695a24a98b96446dda48/tools/v8_ppo_train.py)。
- Chen et al., [AlphaDefect: Expert-Level AI for Slay the Spire 2](https://arxiv.org/html/2611.31076v1)，2026 年 11 月 23 日，重点为 §2.2–2.4、§3.3、§4、附录 B/F；[公开实现](https://github.com/hmty-CHEN/AlphaDefect-Public)。
- SpireNet：[项目仓库](https://github.com/YuuLuo/spirenet)、[训练记录](https://github.com/YuuLuo/spirenet/blob/main/docs/TRAINING.md)、[v2.1 发布结果](https://github.com/YuuLuo/spirenet/releases/tag/v2.1)、[模型](https://github.com/YuuLuo/spirenet/blob/main/py/spire/model.py)、[Actor](https://github.com/YuuLuo/spirenet/blob/main/py/spire/actor.py)。
- Schulman et al., [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347)，2017；[High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438)，2015。
- Ng, Harada and Russell, [Policy Invariance Under Reward Transformations](https://people.eecs.berkeley.edu/~russell/papers/icml99-shaping.pdf)，1999。
- 站内延伸阅读：[模型后训练中的 RLVR 与 LoRA：原理、组合与训练环境](/posts/rl-post-training-environments/)。
