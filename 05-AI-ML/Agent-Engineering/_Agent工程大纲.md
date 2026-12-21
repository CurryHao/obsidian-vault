---
tags: [MOC, agent, skill, mcp, harness, outline]
category: 05-AI-ML/Agent-Engineering
created: 2026-11-05
updated: 2026-11-05
---

# 🧰 Agent 工程大纲：Skill / MCP / Harness

> 当前 vault 只有 RAG 评测笔记，Agent 工程三类核心知识均为空白。本文件是**缺口大纲**：规划补充 **20 篇笔记**，按「Skill 能力封装 → MCP 能力接入 → Harness 运行编排」组织。正文尚未生成，生成后另建 `_MOC-agent` 收口。

## 🧭 三者关系

```text
Skill  = 做什么：把指令、脚本、资源封装成可复用能力
MCP    = 怎么接：用标准协议把外部工具与数据接进模型
Harness= 怎么跑：循环、上下文、状态、护栏、评测的运行时骨架

Skill ──封装──┐
MCP   ──接入──┼──→ Harness ──→ Agent 实际执行
Harness ──编排─┘
```

| 概念 | 解决的问题 | 不负责的事 |
|------|------------|------------|
| Skill | 能力如何描述、按需加载、复用与分发 | 不定义跨进程传输协议 |
| MCP | 工具/数据如何以统一协议暴露给 Host | 不决定任务规划与循环策略 |
| Harness | 模型如何循环调用工具、管理上下文与状态 | 不规定能力本身怎么写 |

## 🎯 优先级说明

| 标记 | 含义 | 处理策略 |
|------|------|----------|
| 🔴 P0 | 建立概念与安全边界，决定后续能否落地 | 第一批优先补齐 |
| 🟡 P1 | 开发与集成核心能力 | 第二、三批补齐 |
| 🟢 P2 | 进阶、生态与选型 | 第四批或按项目驱动 |

## 🧩 Skill：能力封装

| 优先级 | 计划笔记 | 核心要点 | 建议批次 |
|--------|----------|----------|----------|
| 🔴 | Agent Skill 概念与能力边界 | Skill vs Tool vs Prompt vs Agent、技能包组成、按需加载与上下文节省 | 第一批 |
| 🟡 | Skill 的结构与渐进式披露 | `SKILL.md`、frontmatter 元数据、触发描述、脚本/资源分层、渐进式加载 | 第二批 |
| 🟡 | Skill 设计与拆分模式 | 单一职责、触发词与适用边界、组合复用、指令与脚本的取舍、反模式 | 第二批 |
| 🟡 | Skill 加载、权限与运行时 | 发现与匹配、上下文注入、allowed-tools、权限范围、失败降级 | 第二批 |
| 🟢 | Skill 测试、版本与分发 | 触发准确率、指令遵循评测、回归用例、版本管理、打包与注册表 | 第四批 |

## 🔌 MCP：Model Context Protocol

| 优先级 | 计划笔记 | 核心要点 | 建议批次 |
|--------|----------|----------|----------|
| 🔴 | MCP 概念、架构与生态 | Host/Client/Server 三角色、JSON-RPC 2.0、能力协商、为什么需要标准化协议 | 第一批 |
| 🔴 | MCP 核心原语：Tools / Resources / Prompts | 三类原语语义、Schema 定义、调用与返回、与普通函数调用的差异 | 第一批 |
| 🟡 | MCP 传输层与连接生命周期 | stdio、SSE、Streamable HTTP、initialize、capabilities、断线与重连 | 第二批 |
| 🟡 | MCP Server 开发实战 | 官方 SDK、工具注册、参数校验、错误码、分页、日志与资源暴露 | 第二批 |
| 🟡 | MCP Client 与 Host 集成 | 多 Server 发现与路由、工具聚合、上下文注入、鉴权与用户授权 | 第三批 |
| 🔴 | MCP 安全、权限与信任边界 | 工具输出注入、混淆代理、最小权限、OAuth、沙箱与审批点 | 第一批 |
| 🟢 | MCP 测试、部署与版本演进 | 协议一致性测试、Mock Server、集成测试、远程部署、网关与限流、版本兼容 | 第三批 |

## ⚙️ Harness：运行编排

| 优先级 | 计划笔记 | 核心要点 | 建议批次 |
|--------|----------|----------|----------|
| 🔴 | Agent Harness 概念与核心组成 | 循环、规划器、工具执行器、上下文管理、记忆、护栏、终止条件 | 第一批 |
| 🔴 | Agent 循环、规划与工具编排 | ReAct、Plan-Execute、Reflection、最大步数、失败重试、工具选择策略 | 第一批 |
| 🟡 | 上下文、压缩与记忆管理 | 上下文窗口预算、摘要压缩、检索注入、短期/长期记忆、遗忘与冲突 | 第三批 |
| 🟡 | 状态、检查点与可恢复执行 | 会话状态、Checkpoint、断点恢复、幂等、人工介入与审批中断 | 第三批 |
| 🟡 | 多智能体、并行与任务编排 | Subagent、Fan-out/Fan-in、Handoff、通信协议、死循环与收敛控制 | 第三批 |
| 🔴 | 护栏、审批与安全沙箱 | 工具白名单、参数校验、代码执行沙箱、数据外泄防护、成本与步数上限 | 第二批 |
| 🟡 | Harness 可观测性、评测与回归 | Trace/Span、Token 与成本、回放调试、Trajectory Eval、CI 回归门禁 | 第四批 |
| 🟢 | 主流 Harness 框架对比与选型 | LangGraph、OpenAI Agents SDK、Claude Agent SDK、AutoGen、自研取舍 | 第四批 |

## 📌 学习路径建议

```text
Skill
  → Skill 概念与边界 → 结构与渐进式披露 → 设计与拆分
  → 加载/权限/运行时 → 测试与分发
MCP
  → 架构与生态 → 核心原语 → 传输与生命周期
  → Server 开发 → Client/Host 集成 → 安全边界 → 测试与部署
Harness
  → 核心组成 → 循环与规划 → 护栏与沙箱
  → 上下文与记忆 → 状态与恢复 → 多智能体编排
  → 可观测与评测 → 框架选型
```

## ⚠️ 补齐时的注意事项

- 先把「Skill / Tool / MCP Server / Harness」四者边界讲清，否则容易把协议、能力包和运行时混为一谈。
- MCP 协议仍在演进，落库时在 frontmatter 标注 `updated`，并注明依据的协议版本或 SDK 版本。
- 安全内容不要只写「加鉴权」：MCP 的重点是工具输出注入与混淆代理，Harness 的重点是工具越权、沙箱逃逸与数据外泄。
- Skill 与 Harness 的评测可复用 [[_LLM与Agent测试大纲|LLM 与 Agent 测试大纲]] 的指标与轨迹评测方法，避免重复造轮子。
- 正文生成后新建 `_MOC-agent`，并在 [[HOME|TechVault 主页]] 的 AI/ML 入口补链。

## 🔗 相关索引

- [[_LLM与Agent测试大纲|🤖 LLM 与 Agent 测试大纲]] — 评测、轨迹与安全测试方法
- [[_LLMWiki大纲|🧠 LLM Wiki 知识大纲]] — 用 LLM 持续维护知识库
- [[_MOC-ragas|📚 Ragas 知识地图]] — RAG 评测与测试集生成
- [[_MOC-testing|🗺️ 测试基础知识地图]]
- [[HOME|🏠 TechVault 主页]]
