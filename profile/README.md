<p align="center"><img src="assets/loom-icon.png" alt="LOOM logo" width="160" /></p>

<h1 align="center">LOOM Community</h1>

<p align="center"><strong>Loop Orchestration &amp; Operations Management</strong><br />Governed agents you can replay, gate, and budget.<br />可重放、可门禁、有预算的治理型 Agent。</p>

**LOOM** is an open-source ecosystem for building governed agents. It turns agent runs into inspectable workflows with replayable journals, approval gates, and hard budgets for tokens, time, and tool calls.

LOOM 是一个构建治理型 Agent 的开源生态。它把 Agent 运行组织成可检查的 workflow，并提供可重放日志、审批门禁，以及 token、时间和工具调用的硬预算。

## Principles / 原则

- **Replayable / 可重放** — Preserve decisions, tool calls, and side effects for replay and audit。保留决定、工具调用和副作用，支持重放与审计。
- **Gated / 可门禁** — Bind risky writes, deletions, and network actions to explicit approval parameters。高风险写入、删除和网络动作绑定明确的审批参数。
- **Budgeted / 有预算** — Bound tokens, time, and tool calls with enforceable limits。用可执行的限制约束 token、时间和工具调用。

## Projects / 项目

| Project | English | 中文 |
| --- | --- | --- |
| [loom](https://github.com/loom-community/loom) | Core Python runtime for governed agents, including workflow IR, MCP/Skills, multi-agent teams, Studio, journals, gates, and budgets. | 治理型 Agent 的 Python 核心运行时，包含 workflow IR、MCP/Skills、多智能体团队、Studio、日志、门禁和预算。 |
| [loom-code](https://github.com/loom-community/loom-code) | Governed Rust coding agent built on the LOOM harness. | 基于 LOOM harness 构建的治理型 Rust coding agent。 |
| [loom-agent](https://github.com/loom-community/loom-agent) | Multi-endpoint personal agent with a LOOM governance kernel. | 带 LOOM 治理内核的多端 personal agent。 |
| [loom-evolve](https://github.com/loom-community/loom-evolve) | Governed scaffold evolution engine for RSI experiments. | 面向 RSI 实验的受治理 scaffold 进化引擎。 |
| [loomia](https://github.com/loom-community/loomia) | Tiny hand-written PyTorch LLM for learning model fundamentals. | 用于学习模型基础的手写极小 PyTorch LLM。 |
| [loomia-train](https://github.com/loom-community/loomia-train) | Training companion for data, pretraining, SFT, PEFT, RL, and weights. | 覆盖数据、预训练、SFT、PEFT、RL 和权重的训练配套项目。 |
| [loomia-infer](https://github.com/loom-community/loomia-infer) | Teaching-scale inference engine with KV caching, scheduling, streaming, and a minimal OpenAI-compatible endpoint; no real checkpoint or quality/performance claim. | 教学规模推理引擎，包含 KV cache、调度、流式输出和最小 OpenAI 兼容端点；不提供真实 checkpoint，也不宣称质量或性能。 |
| [loomia-eval](https://github.com/loom-community/loomia-eval) | Local deterministic evaluation framework with explicit task, adapter, scorer, and report boundaries; tiny fixtures validate mechanics only. | 本地确定性评测框架，明确 task、adapter、scorer 和 report 边界；tiny fixture 只验证机制。 |
| [docs](https://github.com/loom-community/docs) | Bilingual English and Simplified Chinese documentation site. | 英文与简体中文双语文档站。 |

## Getting Started / 开始使用

Install the runtime:

~~~bash
pip install loom-runtime
~~~

Read the [English documentation](https://loom-community.github.io/docs/) or [中文文档](https://loom-community.github.io/docs/zh/)。Each repository README records its own installation steps, status, license, and current limitations。

## Contributing / 参与贡献

Issues, discussions, and pull requests are welcome in the relevant repository。Please read that repository's bilingual README before contributing。

欢迎在对应仓库提交 issue、参与讨论和发起 pull request。贡献前请先阅读该仓库的中英双语 README。
