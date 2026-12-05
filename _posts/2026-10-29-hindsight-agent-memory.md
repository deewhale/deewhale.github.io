---
layout: post
title: "Hindsight 记忆管理原理：写入、检索、归纳与更新"
description: "解释 Hindsight 怎样把对话和文档组织成事实、归纳和持久答案，并沿 v1.1.0 源码与官方模拟原型分析写入、召回、反思及更新。"
image: "/assets/images/posts/hindsight-agent-memory-mechanism.png"
image_alt: "上排三张卡展示提供来源、提取事实和后台归纳，下排两张卡区分 recall 取回材料与 reflect 多步取证推理"
date: 2026-10-29 11:54:37 +0800
display_date: 2026-10-29
last_modified_at: 2026-11-09 17:50:43 +0800
categories: [开源拆解, AI 工程]
tags: [Hindsight, Agent, 长期记忆, 架构拆解]
---

Hindsight 是一个面向 Agent 应用的独立长期记忆服务。在整体协作边界上，上层业务 Agent 仍负责自身的主模型推理、工具编排与外部动作执行，而应用层将需要跨会话留存的对话、文档与人工反馈提交给 Hindsight 完成结构化加工、存储与持续演进；在后续任务中，应用既可以向它检索相关证据交由上层模型推理，也可以委托记忆服务围绕特定问题执行多步取证并生成综合答案。

跨会话复用的记忆需求天然呈现多层结构：刚发生的事件与具体约定需要能够立即被精确检索；反复出现的零散记录需要沉淀为跨会话的稳定归纳；高频复用的固定流程问题则需要维护一份随时可读的综合答案；与此同时，任何经过抽取或综合的内容都必须保留回溯至原始材料的核查路径。

本文基于 Hindsight v1.1.0（提交 `a5a619b5`）源码与官方 Cookbook 模拟原型 CableConnect（提交 `38e17c65`），从数据分层、写入加工、后台归纳与标签治理、多路召回、反思推理与持久答案刷新，以及版本更新与撤回传播六个层面，系统拆解其长期记忆管理架构。

## 一、记忆对象分层与读写职责边界

将历史记录移出上下文窗口只是解决了存储容量问题；决定后续任务推理效率与准确率的，是记忆服务如何按使用频率、细节粒度与新鲜度需求组织数据对象。Hindsight 在架构上划分了六类职责清晰的对象：

| 架构层次 | 核心对象 | 职责与对应的使用需求 |
| --- | --- | --- |
| **空间与治理边界** | `Bank` | 承载独立的记忆隔离空间，统一管理抽取、归纳、反思策略配置与访问控制边界 |
| **来源持久化层** | `Document` | 标识一份独立来源材料，记录 `document_id`、内容哈希及按策略保留的原始全文 |
| **来源持久化层** | `Chunk` | 保存来源文档切分后的文本块及其顺序，作为事实抽取输入与原文回读的定位单位 |
| **原子记忆层** | `World / Experience Fact` | 从文本块抽取的原子级事实，关联实体、发生时间及来源 `document`/`chunk`，支持新材料即时检索 |
| **演进归纳层** | `Observation` | 后台持续综合相关事实与已有归纳，维护针对特定实体及其某一方面的演进认知 |
| **持久答案层** | `Mental Model` | 围绕应用显式定义的长期固定问题生成的综合答案，随底层记忆演进按策略刷新 |

围绕这六类对象，Hindsight 的读写生命周期形成一条清晰的数据流转管道：

```text
[应用提交来源材料] ──► retain ──► Document / Chunk ──► World / Experience Facts（即时可检索）
                                                                   │
                                                       后台 Consolidation
                                                                   ▼
                                                            Observations（演进归纳）
                                                                   │
                                                  按策略触发 full / delta 刷新
                                                                   ▼
                                                            Mental Models（持久答案）

读取路径：
  ├─ recall  ──► 多路检索与重排 ──► 返回 Facts / Observations / Chunks 交由上层 Agent 推理
  ├─ reflect ──► 内部推理 Agent 调用搜索与 expand 工具 ──► 基于证据多步取证生成当次回答
  └─ get_mental_model ──► 直接读取已维护的持久综合答案
```

事实层、归纳层与持久答案层各自拥有独立的更新节奏与新鲜度水位，应用层可根据当前任务对原始细节、推理开销和生效时效的要求，组合调用上述接口。

## 二、Retain：来源接入、事实抽取与异步状态流转

### 1. 选择性提交与语境标注

记忆写入的起点由应用层控制。官方 Cookbook 的 CableConnect 客服助手模拟原型（`applications/cable-co/backend/app/services/agent_service.py`、`memory_service.py`）展示了典型的受控写入设计：原型关闭了自动全量存储对话与自动盲目注入记忆，而是仅当人工客服否决助手的操作建议时，由应用组装客户对话、已调用的工具及返回结果、原建议与客服拒绝理由，并附加场景类别、`context` 与 `feedback` 标签后提交给 Hindsight。

这些结构化标签帮助后续加工准确识别角色与适用边界。例如针对“派发技术人员之前应如何调查、是否先运行诊断”这一主题，提交材料同时保留了触发条件与客服纠正理由，避免只抽取出一句脱离前提的操作结论。

### 2. 抽取流水线、视角区分与时间层次

在 v1.1.0 源码中，写入链路从 Python 客户端的 `retain`、`retain_batch` 经由 HTTP 接口 `retain_memories`，进入 `MemoryEngine.retain_batch_async` 与 `engine/retain/orchestrator.py::retain_batch`（及 `fact_storage.py`）。服务依次执行文本分块、模型事实抽取（含实体、发生时间与关联关系）、向量计算、实体解析与持久化落库。

加工过程引入了三项关键的语义约束：

- **视角归属（`world` vs `experience`）**：`world` 描述外部世界客观事件，`experience` 描述当前 `bank` 所代表 Agent 自身的经历。当用户在对话中以第一人称“我”陈述事实时，抽取层应将其归类为用户的外部事实，依据说话者与 `bank` 的身份关系而非代词字面进行归属判定。
- **实体解析边界**：服务结合名称、共现等信号关联不同记录中的同一实体；若应用侧持有权威业务主键，应在输入材料中显式提供，减少仅靠名称相近引发的实体错连。
- **四维时间模型**：输入附带的 `timestamp` 作为解析“昨天”“上周”等相对时间表达的锚点；`occurred_start` 与 `occurred_end` 记录事件实际发生区间；`mentioned_at` 记录该陈述被提及的时间；系统另行记录物理入库时间。当一份旧反馈在事后补录时，区分发生时间与入库时间是后续归纳判断规则演进方向的前提。

### 3. 异步进度状态与原文保留策略

在异步接入时，需要准确区分客户端协程与服务端异步执行。Python SDK 中的 `await client.aretain(...)` 仅表示客户端异步调用，默认仍会等待服务端完成事实抽取与落库；只有显式传入 `retain_async=True`，服务端才立即返回 `operation_id` 并将抽取转入后台执行，调用方需通过查询 operation 状态确认落库进度。

进一步看，一次反馈写入后会依次跨越四个状态水位：**已受理（Accepted） → 事实可检索（Facts Indexed） → 归纳已更新（Observations Consolidated） → 长期答案已刷新（Mental Models Refreshed）**。若下一场任务紧随反馈立即启动，只查询 `observations` 可能尚未反映最新纠正。应用可在“等待归纳完成（增加延迟）”与“同时召回新写入的 raw facts 由上层模型临时综合（增加当轮上下文开销）”之间按时效需求权衡。

此外，v1.1.0 默认开启 `store_document_text` 以保存原始文本与分块内容。若出于数据最小化要求将其关闭，系统仍会保留抽取出的事实与内容哈希，但 `original_text` 与 chunk 文本将无法用于后续原文核查。应用需在合规最小化与审计可核查性之间明确取舍，并将提取文本与原始 PDF、图片等二进制附件归档分开管理。

![上排展示来源进入 retain 后形成事实并后台归纳，下排区分 recall 返回材料和 reflect 继续取证推理](/assets/images/posts/hindsight-agent-memory-mechanism.png)

图中上排呈现来源经 `retain` 形成原子事实并进入后台归纳的加工链路；下排呈现 `recall` 返回材料与 `reflect` 多步取证两条读取通道，`mental model` 则在旁路独立维护。

## 三、Consolidation：后台归纳机制与标签访问控制

随着历史记录累积，每次任务都从头读取大量零散事实会重复消耗推理资源。Hindsight 通过后台 `consolidation`（核心实现位于 `engine/consolidation/consolidator.py` 与 `prompts.py`）将跨记录整理前置到异步阶段。

### 1. 面向“实体 + 单一方面”的增量归纳

`consolidator.py` 首先调用 `_find_related_observations`，用新写入的 facts 在对应标签范围内检索相关的已有 observations 及其支撑事实；随后将本批新 facts 与候选旧 observations（含 ID、正文、支持数量、时间及来源信息）一并提交给模型进行比对。

其核心设计约束在于**匹配粒度限定为“实体及其某一方面”**，而非宽泛的人物或主题画像。官方提示词给出了清晰示范：当同一批输入同时包含“Alice 卖掉了旧车”与“Alice 工作时长较长”两条事实时，前者用于更新关于 Alice 车辆状态的既有观察并保留出售日期，后者则新建一条关于工作时间的独立观察，避免将互不相关的属性揉进一段笼统总结。

模型以结构化 JSON 返回 `creates`、`updates` 与 `deletes` 三个操作数组：更新项明确指定目标 `observation_id`、替换后的完整正文 `text`（要求保留未被新事实推翻的原有有效条件，而非机械追加）、本批新增的 `source_fact_ids` 与更新理由。程序侧校验引用事实 ID 的合法性、重算向量并落库。模型负责语义归并与变更判定，程序负责维护 ID、正文与支撑血缘的结构一致性。

对于 `proof_count`（支持事实计数），工程上应将其理解为“证据条目规模”而非“结论正确概率”——若同一条错误记录被重复写入，同样会推高支持计数。针对 CableConnect 的排错反馈，应用还需核查归纳正文是否保留了适用前提与纠正理由，防止将带条件的局部经验过度泛化为无条件规则。

### 2. Observation Scope 与访问控制边界

归纳不仅改变内容形态，还通过 `observation scope` 策略决定派生观察携带哪些标签，进而影响后续可见范围。v1.1.0 提供四种派生模式：

| 派生模式 | 标签生成规则 | 维护成本与可见性边界 |
| --- | --- | --- |
| `combined` | 按输入事实的完整标签组合生成归纳 | 组合数量可控，仅匹配完整标签集合 |
| `per_tag` | 为输入中的每个独立标签分别维护归纳 | 维护量随标签数线性增长，支持按单标签检索 |
| `all_combinations` | 覆盖所有非空标签子集 | 标签数为 `n` 时最多产生 `2^n - 1` 个组合，写入与维护开销最高 |
| `shared` | 将派生归纳写入无标签的共享范围 | 源事实即使带有局部标签，归纳结果仍会进入全局共享空间 |

在读取侧（实现见 `engine/search/tags.py`），Python SDK 接收字符串列表形式的 `tags`，默认 `tags_match=any` 以及 `all` 均可能包含无标签记录；启用严格模式可排除无标签记录，但前提是调用方实际传入了非空标签集合。

由此引出一条关键的安全边界：**标签本身只是检索筛选条件，不能替代服务端的访问控制**。特别是使用 `shared` 派生模式时，局部用户的反馈可能经由归纳流入共享观察空间。应用必须在服务端结合已认证身份（tenant、bank 读权限与授权 tag scope）强制收口查询范围；凡需跨用户沉淀为公共知识的材料，必须通过显式脱敏与审核流程处理，不能依赖归纳提示词约束数据不外泄。

## 四、Recall：四路检索融合、预算控制与回源补证

有效召回的第一步发生在应用侧的查询构造。在 CableConnect 原型中，新会话启动时由 `_get_memory_query` 将客户当前的故障描述转化为面向决策的检索问题（例如“派单前应完成哪些诊断步骤与排错核查”），确保检索命中的是可复用的操作规范，而不仅仅是字面相似的客诉描述。

在服务端，`MemoryEngine.recall_async`（实现见 `engine/search/retrieval.py`、`fusion.py` 与 `engine/fact_budget.py`）通过四类检索信号联合寻址，并使用倒数排名融合（Reciprocal Rank Fusion, RRF）消除不同信号的量纲差异：

```text
[应用查询 query + scope + query_timestamp]
      │
      ├──► 语义信号（Vector Similarity）───────► 捕捉同义改写与语义相近事实
      ├──► 关键词信号（PostgreSQL ts_rank_cd）──► 保留专有名词、错误码等精确匹配
      ├──► 图关系信号（Graph Traversal）────────► 沿实体、语义、时间与因果边扩展关联节点
      └──► 时间信号（Temporal Window）──────────► 在时间窗口内定位并沿时间关系扩展
                    │
                    ▼
        [RRF 融合：score += 1 / (60 + rank)] ──► 可选重排（Rerank）──► 预算裁剪与补证装配
```

上述四类信号代表逻辑分工而非固定拆分为四个独立微服务——例如在 PostgreSQL 路径中，语义与关键词检索可合并在单条查询内完成。同时，多路召回优化的是相关性覆盖，若一条错误抽取同时命中关键词与向量索引，其本质仍是同一条错误事实，可靠性判断仍需回到来源与反馈身份。

在召回结果装配阶段，有四组控制参数直接影响上下文质量：

1. **探索深度与返回载荷分离（`budget` vs `max_tokens`）**：`budget` 控制图扩展与候选搜索的探索广度，`max_tokens` 控制最终返回事实文本的 token 上限（`engine/fact_budget.py`）。提高 `budget` 同时收紧 `max_tokens`，可以在更大候选池中精选少量高相关材料；实现上会尽量装入完整事实，遇到过长条目时跳过并尝试后续较短条目，在正预算下若所有条目均超限则保底返回排名最高的一项。由于 `max_tokens` 仅统计事实正文，整个 HTTP 响应 JSON 及上层提示词仍需应用侧统一管控预算。
2. **两级回源补证（`include_source_facts` 与 `include_chunks`）**：读取 observation 时，开启 `include_source_facts` 可带回支撑该归纳的底层原子事实（核查归纳依据），开启 `include_chunks` 可带回原始文本块（核查抽取是否漏掉原话限定条件），两者各自受独立预算与截断控制；如需审查整篇上下文，可沿来源 ID 进一步读取完整 `document`。这一“先定位、再回读原文”的分层取证思路与[企业级知识库设计与治理](/posts/enterprise-knowledge-governance/)中的溯源机制一脉相承。
3. **软性时间加权与硬性日期过滤分离**：`query_timestamp` 为本次提问中的相对时间词提供锚点，`temporal_window` 仅约束时间检索路径，语义与关键词等其他路径仍可能召回窗口之外的高相关事实。当业务需要严格穷举某个日期区间内的全部记录时，应调用带日期过滤与分页的列表接口，而非依赖多路排序召回。
4. **归纳优先与去重（`prefer_observations`）**：同时召回 observations 与 raw facts 时，开启 `prefer_observations` 会剔除已被返回归纳覆盖的原始事实，为更多未覆盖候选腾出上下文配额。对于尚未完成后台归纳的新近反馈，仍需保留读取 raw facts 的通道，避免新规则出现生效空窗。

## 五、Reflect 与 Mental Model：按需取证与持久答案

当应用不希望上层 Agent 自行拼装证据，而是由记忆服务直接完成多步取证与综合时，Hindsight 提供了 `reflect` 与 `mental model` 两种互补机制（实现见 `engine/memory_engine.py`、`engine/reflect/agent.py`、`tools.py` 与 `engine/mental_model_refresh.py`）。

### 1. Reflect：工具驱动的按需取证循环

在 `MemoryEngine.reflect_async` 中，服务为内部推理 Agent 绑定了五个专用工具：`search_mental_models`、`read_mental_models`、`search_observations`、`recall` 与 `expand`，随后启动 `run_reflect_agent`。内部 Agent 可以先查阅已有持久答案与归纳，若发现证据不足或条件模糊，再动态调用 `recall` 检索原子事实，或调用 `expand` 读取底层 `chunk` 与 `document` 原文，整个循环受迭代步数、超时与上下文预算约束。

在权限与忠实度控制上，`expand` 会在每一层执行独立的读取权限校验（能看到某条 fact 不代表自动有权展开其所属的完整 document），且依赖源文本保留配置；同时，reflect 最终输出的引用列表会与本次工具调用实际取回的记忆集合进行核对，确保每条引用均可沿 ID 回读。

Bank 级别的策略配置（`retain_mission`、`observations_mission`、`reflect_mission`、`disposition` 及 `directives`）用于引导模型在抽取、归纳与推理时的侧重点；而在执行安全上，仍需由业务侧的审批门控（如 CableConnect 中的人工客服审批）把守最终外部动作的放行权。

### 2. Mental Model：围绕固定问题的持久综合答案

对于每次任务都会反复询问的稳定主题（如 CableConnect 预设的沟通风格、工单结束流程、调查排错规范与政策规则），每次现场执行 `reflect` 会带来重复延迟与算力消耗。应用可以通过指定 `name`、`source_query` 与范围创建 `mental model`，将“现场反复综合”前置为后台维护的持久知识文档，运行时通过 `get_mental_model` 直接读取。

Mental model 支持两类刷新机制：`full` 刷新基于最新记忆重新综合全文；`delta` 刷新仅读取上次输入水位之后的新增变化，以结构化操作增量更新已有文档的对应片段。评估一份持久答案是否过时，必须联合观察两个时间水位：

- **`last_refreshed_at`**：上次刷新任务完成的时间；
- **`last_memory_seen_at`**：本次刷新实际纳入计算的输入记忆水位。

若刷新执行期间又有新反馈入库，即便 `last_refreshed_at` 晚于该反馈的写入时间，只要 `last_memory_seen_at` 早于该反馈，当前答案仍未吸收这条新知识。自动刷新策略上，`refresh_after_consolidation` 在 v1.1.0 默认关闭，应用可在“归纳后自动触发”与“按 `refresh_cron` 定时触发”之间二选一（二者互斥），并配合最小刷新间隔合并高频写入；同时需监控自动刷新任务的失败告警，防止系统在无感知状态下持续读取陈旧答案。

| 任务读取场景 | 推荐调用方式 | 核心架构观察点 |
| --- | --- | --- |
| 上层 Agent 自主决定如何使用证据 | `recall` | 事实类型、标签范围、返回预算与回源补证配置 |
| 面对多变问题需深度取证并直接成文 | `reflect` | 内部工具调用轨迹、引用核对结果与单次推理成本 |
| 反复读取稳定流程或固定主题规范 | `get_mental_model` | `source_query` 定义、输入水位 `last_memory_seen_at` 与刷新任务状态 |

## 六、来源修订、纠错与失效传播

长期运行的记忆系统必须能够处理信息变更、抽取纠错与来源撤回，不同层级的变更需要走对应的数据修复路径。

### 1. 文档标识、并发追加与异步去重

- **`document_id` 与更新模式**：应用应将业务侧的会话线程、工单或文件 ID 稳定映射到 `document_id`，避免每次同步都生成新文档导致后续归纳将同一来源重复计为多份证据。默认 `replace` 模式整篇更新文档，`append` 模式在已有正文后追加，底层结合 chunk hash 复用未变化分块以降低重算开销（关闭原文保存后 `append` 不再具备自然拼接基础）。
- **并发写冲突保护**：`retain` orchestrator 在写入前读取基底内容哈希并执行加锁比对；若 `append` 处理期间基底文档已被其他写入修改，系统抛出 `ConcurrentAppendConflict`，交由调用方重读最新基底后重试。
- **异步任务幂等标识**：异步写入时由客户端预先生成 `operation_id`，在网络超时或响应丢失重试时复用同一 ID，防止重复提交后台任务（同步写入不使用该去重路径）。`document_id` 标识来源实体，`operation_id` 标识单次提交作业，二者需分开管理。

### 2. 分层纠错与迟到旧事实保护

当原始反馈本身被业务方修正时，应更新源文档或提交带有准确发生时间的新材料，由流水线沿来源向下游重算；当源文档正确而抽取层误解了实体、日期或限定条件时，v1.1.0 支持直接编辑 `world`/`experience` facts 的文本、时间或实体字段并重算向量，或调用 `invalidate` 将错误事实移入可恢复归档（后续可 `restore`）。需要明确的是，针对 fact 层的手工修订独立于源文档——若后续触发源文档 `reprocess`，系统会从原文重新抽取并覆盖手工修改，因此运维界面应清晰提示操作所处的层级。

在时间冲突处理上，面对迟到的历史旧材料，区分发生时间与提及时间至关重要。除 v1.1.0 稳定版已有的时序处理外，Hindsight 主线提交 `6da3b8a5` 进一步增强了同日修订下旧事实覆盖新归纳的保护，为既有归纳增加“比当前输入更新”的标记。落地采用时应锁定版本，并在回归测试中专门验证迟到旧材料场景。

### 3. 撤回清理与下游过期判定

删除 `document` 会级联清理关联的原子事实、图关系以及失去支撑的派生 observations（关联附件的物理擦除属于后置尽力清理，逻辑删除与外部备份/导出擦除需在合规审计中区分观察）。对于独立存储的 `mental model`，v1.1.0 通过 `compute_mental_model_is_stale` 同时检查输入水位与 `based_on` 支撑事实是否仍处于活跃状态，并在删除或手工修订路径上为开启自动刷新的模型调度更新。

由此，撤回操作沿“来源/事实失效 → 支撑关系断开 → 判定持久答案过期 → 调度异步刷新”传播。由于后台归纳与模型刷新存在异步窗口且可能失败（同时批量列表接口采用较轻量的水位检查，与逐个核查撤回依据存在短暂视图差异），撤回验收必须穿透核对四项状态：raw fact 不再被召回、observation 已更新或移除、mental model 不再陈述旧结论，以及对应的刷新作业已成功终结。

## 七、接入验证与全链路成本权衡

将 Hindsight 接入生产 Agent 系统时，验证体系应覆盖“写入保真 → 召回命中 → 动作改变 → 更新撤回”完整闭环。参照 CableConnect 原型的评测思路：

1. **写入与加工核查**：检验提交材料是否完整保留拒绝理由、适用条件与工具结果；核对抽取出的 facts 是否准确区分说话者，observations 是否完整保留前置条件。
2. **召回与取证核查**：检查应用构造的查询是否对准决策目标、授权 scope 是否匹配、预算裁剪是否挤掉关键限定；使用 `reflect` 时不仅核对最终引用列表，还应审计其实际调用的工具步骤与展开内容。
3. **行为与回归验证**：最终衡量标准落在实际动作——助手是否先完成必要诊断再提出派单、遇到新证据是否动态调整方案、人工否决门控是否依然有效。同时将来源修订、迟到旧反馈、事实归档与依据撤回纳入同一组回归测试，并使用输入条件各异的相似用例区分“机械复述历史”与“按条件复用经验”。关于执行级验证与持续回归的组织方法，可进一步参考[Agent 评测体系设计](/posts/agent-evaluation-system-design/)。

在系统成本建模上，写入阶段承担抽取与向量化开销，后台承担 consolidation 与 mental model 刷新开销，在线查询阶段 `recall` 产生向量与可选重排开销，`reflect` 额外增加多步推理开销，而读取既有 `mental model` 则是用后台维护成本换取在线低延迟。架构演进宜从具备明确反馈与动作验收的单类核心任务切入：先将来源标识、权限边界与异步状态机接通并验证行为闭环，再按任务频次与新鲜度容忍度逐步引入持久综合与受控共享知识。

## 主要参考资料

1. 以下实现以 Hindsight v1.1.0（`a5a619b5`）为准。
2. 稳定源码：`hindsight-clients/python/hindsight_client/hindsight_client.py`；`hindsight-api-slim/hindsight_api/api/http.py`；`engine/retain/orchestrator.py`、`fact_storage.py`，用于核对输入、任务状态、文本保留及更新。
3. 稳定源码：`engine/consolidation/consolidator.py`、`prompts.py`；`engine/search/retrieval.py`、`fusion.py`、`tags.py` 与 `engine/fact_budget.py`，用于核对归纳范围、检索融合及预算。
4. 稳定源码：`engine/memory_engine.py`、`engine/reflect/agent.py`、`tools.py` 与 `engine/mental_model_refresh.py`，用于核对临时反思、持久答案刷新、人工修订与撤回依赖；以上 engine 相对路径均位于 `hindsight-api-slim/hindsight_api/` 下。
5. 官方 Cookbook《CableConnect — AI Customer Service Copilot Demo》，固定提交 `38e17c65`；`applications/cable-co/backend/app/services/agent_service.py`、`memory_service.py`。
6. 迟到旧事实的处理变更见 Hindsight 主线提交 `6da3b8a5`。
