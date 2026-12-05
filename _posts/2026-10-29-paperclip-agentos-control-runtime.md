---
layout: post
title: "Paperclip 与 Agno AgentOS：任务管理和执行编排的实现对比"
description: "从控制平面与执行运行面的职责切分出发，系统拆解 Paperclip 的组织任务驱动机制与 Agno SDK、AgentOS 及 Company 的执行编排架构，给出平台选型与组合集成的工程边界。"
image: /assets/images/posts/paperclip-agentos-control-runtime-mechanism.png
image_alt: "Paperclip 从组织配置、adapter 接入走向工作交付；Agno 从 SDK 组件、AgentOS 服务走向 Control Plane 操作界面，另可启用 Company 管理长期任务和审查"
date: 2026-10-29 10:08:20 +0800
display_date: 2026-10-29
last_modified_at: 2026-11-09T18:00:08+08:00
categories: [开源拆解, 系统架构]
tags: [Paperclip, Agno, AgentOS, 任务编排, 控制平面]
---

在多 Agent 协作系统进入生产环境的过程中，工程上需要同时解决两类性质截然不同的问题：一类是**工作控制面（Work Control Plane）**问题——需求如何归属到目标与项目、任务由哪个岗位领取、多人与多 Agent 之间如何交接、产出物在何处审查以及预算如何控制；另一类是**执行编排面（Execution Orchestration Plane）**问题——单次调用中模型如何选择工具、多成员如何传递上下文、确定性步骤与动态推理如何组合，以及长耗时执行如何通过队列可靠推进。

Paperclip 与 Agno（及其服务层 AgentOS 与任务层 Company）分别从这两条路径切入，并在长期任务管理与交付审查上产生交汇。Paperclip 是一个面向 AI Agent 工作管理的网页应用，核心模型围绕组织、岗位、看板任务与适配器展开，接入的 Agent 在各自环境中读写文件、调用模型，并将进展与产物回传至任务记录。Agno 则以 Python 框架起步，先在代码层定义 Agent、Team 与 Workflow，再经由 AgentOS 暴露为可调用的运行服务，并通过可选的 Company 模块叠加项目、任务与审查能力。

要判断两套系统各自适合承担哪些环节、以及如何组合使用，需要沿着“组织与组件建模 → 状态流转与交接机制 → 异步执行、审批与预算治理 → 组合拓扑”四条主线，逐层拆解它们的真实实现。

## 架构分层：控制面起步与运行面起步的根本差异

两套系统的核心差异，源自它们在系统分层中的起点与默认归属。下方的架构对比展示了请求、任务与执行状态在两者中的流动方向：

```text
【路径 A：Paperclip（工作控制面驱动）】
  Organization / Goals / Projects
               │
               ▼
        Issue（任务事实源） ◄─── 人工策略审查 / Execution Policy 结项审查
         │            ▲
   Heartbeat /        │  进展、产物、费用回传（携带 runId）
   Run now 唤醒       │
         ▼            │
      Adapter（协议适配层，如 HTTP Adapter）
               │
               ▼
     外部 Agent 运行环境（自主完成模型推理与工具循环）


【路径 B：Agno / AgentOS / Company（执行运行面驱动）】
  [可选外层] Company（Product / Project / Task / in_review 审查）
               │  绑定 executor_type + executor_id，投递持久队列
               ▼
  Control Plane ──► AgentOS（组件注册表 + 运行 API + 会话/数据库 + Durable Queue）
                         │
                         ▼
         SDK 执行组件（Agent / Team 委托 / Workflow 步骤）
                         │
                         ▼
             模型推理与工具循环（支持工具前 Approval 拦截）
```

在 Paperclip 的架构里，**任务记录（Issue）是跨运行周期的稳定事实源**。一次执行只是围绕某项 Issue 发起的短暂脉冲（Run），执行程序本身位于 Paperclip 之外，通过 Adapter 接入。任务的拆解、转交、退回与结项全部沉淀在控制面中，不要求执行进程常驻内存。

在 Agno 的架构里，**可执行组件（Agent、Team、Workflow）是核心一等公民**。开发者首先在 Python 中确定模型、工具与协作协议，将其封装为具备明确输入输出的运行时单元，再注册到 AgentOS 供外部业务系统调用。只有当业务需要将单次 API 调用延伸为跨周期的交付物管理时，才在 AgentOS 之上显式启用 Company 层。

![Paperclip 与 Agno 的两条使用路径：组织配置并接入执行者，或定义组件并启动服务；两者都可以把执行关联到持续工作的记录与审查](/assets/images/posts/paperclip-agentos-control-runtime-mechanism.png)

*图：上排是 Paperclip 的岗位与工作，通过 adapter 连接 Agent，并在工作台跟踪交付；下排是 Agno SDK 定义的组件，经 AgentOS 提供 API，再由 Control Plane 连接操作。Company 可以在运行服务之上启用，保存长期任务和审查记录；普通组件运行可以直接进入 AgentOS。*

理解这一分层起点后，就可以分别进入两套系统的内部实现，观察任务领取、成员委托、步骤传参和持久队列在微观层面如何运转。

## Paperclip：基于岗位、心跳与原子领取的任务驱动机制

### 组织建模与岗位解耦

Paperclip 官方教程《Create Your First Company》将系统初始化分为四层对象：**Organization（组织）→ Goals（目标）→ Projects（项目）→ Issues（任务）**。目标界定业务意图，项目归集关联工作，Issue 承载具体的执行要求与验收上下文；与之正交的则是 **Agent 岗位体系**，用于声明角色职责、汇报关系以及协作边界。

在教程示例中，系统先建立 CEO 岗位，赋予其读取目标、制定策略与向其他角色分派工作的职责。岗位本身只是一份逻辑定义，要进入可执行状态，必须通过 **Adapter（适配器）** 绑定实际的外部执行程序，并独立配置三类参数：

1. **执行载体**：接入哪套外部 Agent，以及连接参数与认证凭证。
2. **运行环境**：执行程序所在的工作区目录、可读取的材料范围与可用工具权限。
3. **岗位指令**：该角色被唤醒后应遵循的决策规则与工作规范。

这三类配置的解耦带来了明确的结构优势：同一岗位可以平滑替换底层 Agent 或模型，同一套 Agent 也可以挂载到多个岗位并加载不同指令。测试适配器连接验证的是“执行程序能否被正常唤醒与通信”，而岗位指令与 Issue 描述则决定了唤醒之后的具体行为。

### 心跳唤醒与人机方向对齐

Paperclip 并不要求每个岗位维持常驻推理进程，而是通过两种触发器提供执行机会：**手动触发（Run now）** 与 **定时唤醒（Heartbeat）**。每次 Heartbeat 相当于为该岗位分配一个时间片：执行者读取组织目标、当前指派给自己的 Issue 队列及相关上下文，判断下一步动作，完成阶段性推进后回报结果并退出。若任务尚未完成，后续唤醒可继续推进。

在官方《Watching Agents Work》教程中，人机协作的第一个关键边界体现在策略确认阶段：CEO Agent 读取目标与岗位指令后产出执行策略，由用户完成方向审查，确认后再将拆分出的具体子任务放入看板推进。Paperclip 将这些确认决定持久化在组织与任务记录中，使人与 Agent 共享同一份推进入口。

### 原子 Checkout 与双记录追踪模型

当多个运行实例可能同时被唤醒时，防止同一任务被重复执行是控制面必须解决的并发问题。Paperclip 通过附带的官方 Skill 规范了标准执行协议，核心在于**带条件更新的原子领取（Checkout）**：

```text
  [待处理 Issue]
        │
        │  Agent 提交 checkout(agent_id, expected_status, run_id)
        ▼
  ┌──────────────────────────────────────────────────────┐
  │ 服务端前置校验：依赖项满足 + 状态匹配 + 指派对象合法     │
  │               + 当前无其他活跃 run 引用占用            │
  └──────────────────────────┬───────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼ 校验通过（条件更新成功）       ▼ 已被其他有效 run 占用（冲突）
   置为 in_progress，绑定当前 run_id        返回冲突，官方 skill 要求停止处理该任务
              │
              ▼
   读取 Issue / 祖先任务 / 历史评论 ──► 本地环境执行 ──► 携带 run_id 回写结果/状态/阻塞
```

在并发场景下，两个运行同时尝试领取同一 Issue 时，首个成功执行的数据库条件更新会立即改写任务状态与运行引用；第二个请求在校验旧状态或空闲引用时必然失败。官方 Skill 明确要求执行者在遇到“已有其他有效执行占用”的冲突时直接停止处理，避免无效争抢；至于同一 `run_id` 的幂等重入或已结束旧引用的清理，则交由服务端按状态机规则统一收敛。

执行完成后，Paperclip 维护两套正交但互相关联的记录：

- **Issue 记录**：保存跨周期的工作要求、祖先上下文、讨论评论、交付产物与审查状态。即使任务被退回返工，历史上下文仍完整留存，下一位接手角色可直接基于任务记录继续，无需依赖上一位保留活跃的模型对话。
- **Live Run / Runs 记录**：保存单次唤醒的执行过程与追踪信息。所有回写均携带 `run_id`，排查某次执行异常时沿 Run 追溯，核对业务交付沿 Issue 追溯。

## Agno：从 SDK 执行组件到 AgentOS 与 Company 的分层演进

### Agent 与 AgentOS：组件定义与服务化暴露

Agno 将单 Agent 的核心循环直接封装在 Python SDK 中：开发者声明模型、指令与工具集（函数、搜索、数据库或外部接口），由 SDK 驱动“模型决策工具调用 → 执行工具 → 回填观察结果 → 继续推理直至收敛”的标准循环。

当组件需要被 Web 前端、业务后端或其他微服务调用时，只需将其注册到 **AgentOS**。在官方《Run Your First AgentOS》示例中，创建 `Agno Assist` 并暴露为服务的拓扑非常紧凑：

```python
from agno.agent import Agent
from agno.db.sqlite import SqliteDb
from agno.models.anthropic import Claude
from agno.os import AgentOS

db = SqliteDb(db_file="agno.db")
agent = Agent(
    name="Agno Assist",
    model=Claude(id="claude-sonnet-4-5"),
    db=db,
)
agent_os = AgentOS(agents=[agent], db=db)
app = agent_os.get_app()
```

在这段声明中，`Agent` 承载模型（如 `claude-sonnet-4-5`）与会话存储 `db` 的绑定，`AgentOS` 负责组件注册、运行 API 暴露、流式事件返回及会话延续，`get_app()` 输出标准服务端应用。与之配套的 **Control Plane** 是独立的网页操作入口：用户只需将自己部署的 AgentOS 地址接入 Control Plane，即可在界面中列出已注册的 Agent、Team 与 Workflow，发起调试并查看会话、知识库与追踪数据。所有计算与工具访问权限仍完全留在用户部署 AgentOS 的运行环境中。

### Team 与 Workflow：动态委托与确定性编排的分界

多 Agent 协作需要回答三个结构问题：**谁拥有当前控制权、上下文如何传递、下一步调用谁**。Agno 通过 `Team` 与 `Workflow` 两种组件，将控制权分别交给了“模型动态判断”和“程序确定性逻辑”（关于 SDK 内部对象的完整拆解，可参考[《Agno SDK：Agent、Team 与 Workflow 的执行机制》](/posts/agno-sdk-execution/)）。

#### Team：基于工具调用的 Leader 委托机制

在官方 Coordinate Mode 示例中，`Research & Writing Team` 由 `researcher`（整理事实）和 `writer`（组织成文）组成，Team 自身配置 `mode=TeamMode.coordinate` 与 Leader 模型 `OpenAIResponses(id="gpt-5.2")`，并在指令中约定“信息类请求先交 Researcher 收集事实，再交 Writer 润色，最后由 Leader 汇总”。

```python
team = Team(
    name="Research & Writing Team",
    mode=TeamMode.coordinate,
    model=OpenAIResponses(id="gpt-5.2"),
    members=[researcher, writer],
    instructions=[
        "For informational requests, ask the Researcher to gather facts first,",
        "then ask the Writer to polish the findings into a final piece.",
        "Synthesize everything into a cohesive response.",
    ],
)
```

在运行时，SDK 会把可选成员的 ID、名称与 `role` 职责说明注入 Leader 的上下文，并提供标准委托工具 `delegate_task_to_member(member_id, task)`。一次委托遵循严格的父子调用链：

1. Leader 模型读取用户输入、Team 指令与成员清单，决定直接作答或发起委托。
2. 发起委托时，Leader 输出目标 `member_id` 与具体 `task` 文本；SDK 解析参数、定位成员实例并触发运行。
3. 成员使用自身独立的模型、指令与工具循环处理任务并返回结果。
4. 成员返回内容作为工具结果写回 Leader 的消息上下文，SDK 同时将该成员运行记录为父 Team Run 的子 Run ID，供追踪链路回溯。

这里的上下文隔离配置尤为关键：Agno 默认 `determine_input_for_members=True`，意味着成员仅接收 Leader 编写的 `task`；`add_team_history_to_members` 与 `share_member_interactions` 默认均为关闭状态。因此，当 `writer` 需要使用 `researcher` 的调研产出时，要么由 Leader 在第二次委托中显式将材料写入 `task`，要么由开发者主动开启交互共享。成员列表本身只建立组织关系，不自动完成上下文交接。

#### Workflow：步骤序列与显式数据流

相比 Team 将分工决策留给 Leader 模型，`Workflow` 将执行顺序、条件分支与交接边界固定在程序结构中。官方《Workflow Using Steps》示例同样面向文章生产，但定义了 `research`、`writing`、`editing` 三个显式 `Step`，顺序封装进 `Steps` 与 `Workflow`：

```python
research_step = Step(name="research", agent=researcher)
writing_step = Step(name="writing", agent=writer)
editing_step = Step(name="editing", agent=editor)

article_creation_sequence = Steps(
    name="article_creation",
    steps=[research_step, writing_step, editing_step],
)
article_workflow = Workflow(steps=[article_creation_sequence])
```

在数据传递层，Workflow 通过 `StepInput` 封装原始输入与前序结果，通过 `StepOutput` 记录当前步骤产出。函数型步骤可以直接访问 `StepInput` 中的任意字段；而 Agent 型步骤在默认装配消息时，优先取最近一个非空前序步骤的输出作为输入，否则回退至原始输入。这意味着在 `research → writing → editing` 链路中，若 `editing` 仍需校验最原始的写作约束，就必须在中间产出中保留约束或自定义输入装配逻辑。

在工程实践中，两种编排方式支持嵌套组合：Workflow 负责强制性流程节点（例如审核门禁、条件分支与固定顺序），其中的某个 Step 内部可以挂载一个 Team，在受控流程的局部保留动态协作能力。

### Company：运行服务之上的长期任务与交付审查

单次 AgentOS API 调用结束后，系统并不天然保存“该调用归属哪个项目、为何被退回修改、第几次尝试才通过验收”等业务状态。Agno 的 **Company** 模块正是为补齐这一层而设计，需要显式启用，并将工作组织为 **Product → Project → Task** 三层模型。

在官方 `06_execute_tasks.py` 示例中，系统创建名为 `SDK` 的 Product 与一轮 Release 发布 Project，随后新建 “Draft release notes” Task，并在 AgentOS 中注册 ID 为 `draft` 的 Workflow。任务流转的完整生命周期如下：

```text
  Task 创建（brief / evidence）
        │
        │  置为 ready，绑定 executor_type="workflow" & executor_id="draft"
        ▼
  提交执行请求（携带 attempt=1，幂等生成确定性 run_id）
        │
        ▼
  组装标准 JSON 输入：brief + 公司/产品 wiki + evidence + execution_context
        │
        ▼
  投递 AgentOS 持久队列（PostgreSQL）──► Worker 查找本地注册组件执行
        │
        ▼
  执行完成（run 状态为 completed）──► Task 自动进入 in_review
        │
        ├──► 审查不通过 / 需返工 ──► 发起 attempt=2（沿用同一 Task 要求与审查记录）
        └──► 审查通过 ──► Task 进入 done
```

这段机制中有四个工程细节决定了它的系统边界：

1. **输入契约标准化**：Company 投递给底层组件时，会将 `brief`、公司级与产品级 wiki 正文、`evidence` 以及包含任务标识与交付要求的 `execution_context` 序列化为统一 JSON。官方示例中的 `draft` Workflow 甚至可以由确定性函数构成，直接消费该 JSON 并返回待审文本；若执行者切换为 Team，同一份 JSON 则直接作为 Leader 的输入，再由 Leader 拆解委托。
2. **基于 `(task_id, attempt)` 的幂等提交**：同一 Task 下通过 `attempt` 编号区分执行尝试。官方示例连续两次提交 `attempt=1` 时，系统返回相同的 `run_id`，使调用方在网络响应丢失时可以安全重试，而不会意外派生重复运行。
3. **运行完成与交付验收分离**：组件正常返回只标志该次 Run 结束，Task 会进入 `in_review` 状态而非直接 `done`。若执行者为 Team，Company 关联整项 Task 的执行尝试，Team 内部再挂载子成员 Run，两层追踪互不覆盖。
4. **本地队列执行前提**：Company 任务复用 AgentOS 的后台非流式运行接口，依赖持久化数据库、持久队列（官方示例使用 PostgreSQL）及 Worker 进程。根据 Agno v3.1.11 的实现边界，Company 要求绑定**本地注册、可由队列直接调用的组件**；指向其他服务的 `RemoteAgent`、`RemoteTeam` 或 `RemoteWorkflow` 不能直接作为 Company Task 的执行入口。若需接入已适配的外部 Agent，标准路径是将其封装进本地注册的 Workflow 步骤，再由 Task 绑定该 Workflow。

## 核心能力对比：任务交接、过程追踪与扩展接入

将 Paperclip 与 Agno / AgentOS（含 Company）并置在同一套工程维度下，可以清晰看到两者在职责覆盖上的异同：

| 工程维度 | Paperclip 的实现机制 | Agno / AgentOS / Company 的实现机制 |
|---|---|---|
| **执行者定义** | 创建组织岗位，通过 Adapter 接入外部 Agent，独立配置工作区与指令 | 在 Python SDK 中定义原生 Agent 或适配外部 Agent，组合为 Team / Workflow 并注册到 AgentOS |
| **工作提交方式** | 创建 Issue 写明要求并分派至岗位，由 Run now 或 Heartbeat 唤醒 | 直接调用 AgentOS 运行 API；需要长期追踪时创建 Company Task 并绑定执行组件 |
| **协作与交接边界** | 跨岗位通过 Issue 拆分子任务、评论与状态变更交接，不依赖常驻模型对话 | Team 内通过 Leader 委托工具及显式上下文配置交接；Workflow 通过 `StepInput`/`StepOutput` 传递 |
| **并发与幂等控制** | Checkout 接口通过数据库条件更新锁定 `in_progress` 与活跃 `run_id` | Company 以 `(task_id, attempt)` 生成确定性 `run_id`，经持久队列与 Worker 推进 |
| **过程追踪体系** | 双轨记录：Issue 保存需求与产物，Live Run / Runs 记录单次执行 | Control Plane 与 API 查看会话、父子 Run 追踪；Company 外层关联多次尝试与审查 |
| **结果验收机制** | 策略审查对齐方向，Execution Policy 约束 Issue 结项前必须经过 review/approval | 普通 API 直接返回结果；Company Task 完成后进入 `in_review`，审查通过方进入 `done` |

## 生产运行中的三个关键治理边界

当任务管理与执行编排进入真实生产环境，界面上显示的状态往往落后于底层异步系统的真实进度。围绕**异步状态与幂等**、**分级审批点**和**预算硬控制**三个维度，两套系统暴露出的架构约束非常值得逐一核对。

### 1. 远程异步状态追踪、取消传播与外部副作用

Paperclip 的通用 HTTP Adapter 支持配置远端 `url`、请求方法、headers、超时及可选 `payloadTemplate`。默认以 POST 发送 JSON，除模板字段外注入 `agentId`、`runId`、`context`、`connectionInstructions`，并在启用运行时工具时附加 `paperclipRuntimeTools`。需要特别注意的是其返回语义：该固定实现仅校验 HTTP 状态码，成功时即记录 `exitCode: 0` 与请求摘要，**并不会解析响应体中的业务作业结果**。

因此，当远端服务采用“接单入队并立即返回 200”的模式时，Paperclip 本轮记录的仅是“派发请求已被接收”。要闭环跟踪远端作业，接入方必须在连接层维护 `runId` 与远端作业 ID 的映射，持续轮询或监听最终状态，再主动调用 Paperclip 任务接口回写进展、产物与费用。

这一异步链路同样决定了**取消与重试的边界**：

- **取消传播**：在 Paperclip 侧停止等待 HTTP 响应或关闭 Issue，并不会自动终止远端已入队的作业或正在执行的工具调用。取消逻辑必须显式穿透到实际执行器，并确认外部写入动作的终止状态。
- **队列重试与幂等**：AgentOS 的持久队列保证了服务进程重启后任务不会丢失，但 Worker 重试可能重新执行一次 Run。若前一次尝试已对外部数据库或第三方 API 完成写入，重跑将引发重复写入。外部副作用的安全性不能依赖调度层，必须在业务操作层引入幂等键或写前状态校验。

### 2. 三类审查节点的位置与生效范围

在人机协作系统中，“审批”并不是单一功能，按生效时机可分为三个完全不同的控制点：

| 审查层级 | 触发时机 | 约束对象 | Paperclip 对应机制 | Agno 对应机制 |
|---|---|---|---|---|
| **方向审查** | 拆解与派发之前 | 策略方向与任务范围 | 教程中人工审查 CEO 策略后再推进子任务 | 由调用方在发起 Workflow/Task 前控制 |
| **动作前审批** | 受保护工具调用之前 | 阻断高风险外部写入 | 依赖接入的外部 Agent 自身实现 | Agno Approvals Overview：工具执行前暂停，等待批准后恢复 |
| **交付后审查** | 单次执行返回产物之后 | 决定任务能否结项 | Issue Execution Policy（要求 review/approval） | Company Task `in_review` → `done` 状态流转 |

区分这三类节点在工程上至关重要：交付后审查只能决定“是否接受本次结果并允许结项”，无法撤回工具在执行期间已经落盘的外部系统写入。对于不可逆的外部变更，控制点必须前置到工具执行前的动作审批层。

### 3. 预算预留与费用核算闭环

Paperclip 在《Costs & Budgets》中实现了**开工前预算预留（Budget Reservation）**机制：在分派运行、启动付费工作之前，系统针对当前适用的预算策略，将“已记录费用 + 尚未释放的在途预留 + 本次预留额度”之和与总额度比对；若余量不足，则直接拒绝启动该次运行。预留机制约束的是新任务的准入，运行完成后再按实际消耗结算并释放预留；在途调用的强制中止则由独立机制处理。

这套预算闭环的有效性高度依赖**费用回传的完整性**。对于通过通用 HTTP Adapter 接入的远端执行者，HTTP 响应本身不会自动补全底层模型的 Token Usage，必须在连接层显式回传实际消耗，才能使下一次开工判断建立在真实余额之上。

相比之下，Agno 在 SDK 与 AgentOS 层原生提供 `usage`、`metrics` 用于观测消耗，以及并发配置用于限制同时执行的任务数。这些指标与限流能力侧重于运行时可观测性与资源保护，与按组织岗位分配周期性财务预算属于不同层面的治理需求。若系统要求严格的组织级费用上限，需在部署架构中核对并补齐预算拦截流程。

## 平台选型与组合集成拓扑

回到实际工程选型，决策的核心在于明确当前系统最先需要补齐的是哪一层能力，以及谁来充当唯一的工作事实源（Single Source of Truth）。

### 独立选型场景

- **优先采用 Paperclip**：当团队已经拥有一套或多套运行在各自环境中的 Agent（例如本地代码助手、专用自动化脚本或外部模型服务），主要诉求是建立统一的目标与任务看板、明确岗位分工、通过 Heartbeat 周期推进并在统一入口跟踪交付与预算时，Paperclip 的组织控制面路径最为直接。主要实施工作集中在 Adapter 接入、工作区权限隔离与状态回传协议的配置。
- **优先采用 Agno + AgentOS（按需启用 Company）**：当核心诉求是将 Agent 能力作为标准化微服务嵌入业务应用，要求精确掌控内部工具循环、Team 动态委托与 Workflow 确定性步骤，并通过 API 对外提供服务时，应直接从 Agno SDK 与 AgentOS 起步。若该服务进一步需要承接跨周期的项目文档、多轮尝试与人工交付审查，启用内置的 Company 模块即可在单一技术栈内完成闭环。

### 双系统组合集成的边界设计

当组织同时存在两类需求——例如外层需要 Paperclip 统一管理跨多种异构 Agent 的岗位与预算，同时内部某项核心能力适合用 Agno 封装为结构化的 Workflow/Team 微服务——两套系统可以按**“单控制面 + 专职运行面”**的方式组合：

```text
  [Paperclip：唯一任务事实源]
     Issue 需求 / 派发 / 预算预留 / 交付验收
                 │
                 ▼  HTTP Adapter（传入 runId / context）
  [薄连接层（Bridge Service）]
     1. 维护 Paperclip (issue_id, run_id) <-> AgentOS run_id 映射
     2. 轮询/监听 AgentOS 异步执行状态与错误
     3. 汇总产出物与 usage 费用，回写 Paperclip 任务接口
                 │
                 ▼  AgentOS Run API
  [AgentOS：专职执行运行面]
     执行注册的 Workflow / Team（不启用重叠的 Company 验收状态）
```

在这一组合拓扑中，必须严格遵守两条架构纪律：

1. **单一事实源原则**：工作范围的修改权、退回权与最终验收权只保留在 Paperclip Issue 侧。若在 AgentOS 侧同时启用 Company Task 独立管理同一份需求与验收，两个系统各自产生改派、退回与重试后将导致状态分裂。若因架构原因必须双侧建单，需明确规定单向主从同步规则。
2. **连接层补齐异步闭环**：仅将 AgentOS 的运行接口填入 Paperclip HTTP Adapter 只完成了“触发请求”半条链路。连接层必须负责关联两端 `run_id`、区分“查询已有运行”与“发起新尝试”，并将最终结果、失败原因及模型费用准确回传至 Paperclip，使任务状态机与预算预留机制保持闭合。

从架构本质看，Paperclip 与 Agno 分别回答了“如何把多个 Agent 当作组织成员来管理工作”和“如何把多 Agent 协作构建为可编排、可调用的工程服务”。先明确业务中需求提出、执行推进、动作审批与交付验收分别落在哪一层，两套系统的取舍与衔接方式便会水到渠成。

## 实现出处

- Paperclip《Create Your First Company》《Watching Agents Work》《Execution Policy》《Costs & Budgets》及任务服务、heartbeat 与 HTTP adapter 源码：组织配置、原子 checkout、调度唤醒与预算预留。
- Agno《Run Your First AgentOS》《Coordinate Mode》《Workflow Using Steps》《Approvals Overview》《Durable Queue》：组件注册、Team 委托、Workflow 步骤传参、工具执行审批与异步持久队列。
- Agno Company 示例 `06_execute_tasks.py` 与 Agno v3.1.11 发布说明：Product/Project/Task 任务执行、`attempt` 幂等以及外部 Agent 经本地 Workflow 接入的约束。
