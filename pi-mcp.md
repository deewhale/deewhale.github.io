---
layout: default
title: Pi 的会话架构、任务恢复与工具调用
permalink: /topics/pi-mcp/
description: 两篇 Pi 源码拆解：一篇讲会话树与 Durable 持久任务恢复，一篇讲 MCP 工具接入与 Code Mode 程序化调用。
---

<article class="page prose" markdown="1">

# Pi 的会话架构、任务恢复与工具调用

Pi 是一个既能在终端交互、又能通过 SDK 嵌入应用的 Coding Agent。这个专题用两篇文章把它的核心机制拆清楚：

## 1. 会话管理与持久任务恢复

[Pi Harness 架构与 Durable 任务恢复机制](/posts/pi-agent-runtime/)区分了交互式会话与后台托管任务，顺着 `AgentSession`、会话树和 Pi Durable 讲清楚为什么“保存聊天记录”不等于“能断点续跑”。文章重点拆解 `ToolTask` 的检查点与结果提交、子任务取消、持久 Code Mode 与休眠唤醒，并指出实验阶段采用它时需要宿主补齐哪些存储与外部操作恢复逻辑。

## 2. MCP 接入与 Code Mode 调用

[Pi 的 MCP 与 Code Mode：工具接入和程序化调用](/posts/pi-mcp-tool-exposure/)对比了 Direct、Deferred 与 Code Mode 三种工具暴露方式，结合官方 Linear 与 Jev 演示拆解“模型做判断、脚本管编排”的分工，同时指出旧演示代码在当前 MCP 返回结构下需要适配的地方。

## 延伸阅读

- [长运行编程 Agent 的 Harness 设计与故障恢复](/posts/long-running-agent-harness/)
- [Agent 配置的供应链安全：Skills、Hooks 与 MCP](/posts/agent-configuration-supply-chain/)
- [Agent 工具输出压缩能节省多少成本：RTK 实验分析](/posts/agent-compression-total-cost/)

[返回全部主题](/topics/)

</article>
