<p align="center">
  <img src="assets/loom-icon.png" alt="LOOM logo" width="160" />
</p>

<h1 align="center">LOOM</h1>

<p align="center">
  <strong>Loop Orchestration &amp; Operations Management</strong><br />
  Governed agents you can replay, gate, and budget.<br />
  可重放、可门禁、有预算的治理型 Agent。
</p>

**LOOM** stands for **Loop Orchestration & Operations Management**. Like a
loom weaving cloth, LOOM weaves agent runs (the weft) through deterministic
workflow structure (the warp): the warp is fixed and inspectable, the weft
moves through it and produces the result.

LOOM Community builds open-source tools for governed agents whose actions can be inspected, approved, and bounded.

## Principles

- **Replayable** — Runs preserve the decisions, tool calls, and side effects needed for replay and audit.
- **Gated** — Risky writes, deletions, and network actions pass approval gates with the exact parameters that will execute.
- **Budgeted** — Tokens, time, and tool calls run under hard limits.

## Projects

| Project | One-line description | Status | Install | Documentation |
| --- | --- | --- | --- | --- |
| [loom](https://github.com/loom-community/loom) | Minimal extensible agent runtime (`loom-runtime`, import `loom`) | `0.0.12` released on PyPI with MCP stdio fixes and multiagent teams | `pip install loom-runtime` | [Bilingual docs](https://loom-community.github.io/docs/) |
| [loom-code](https://github.com/loom-community/loom-code) | Governed Rust coding agent | `v0.1.1` released with nine assets. Binaries and installers are unsigned and unnotarized. | [Download v0.1.1](https://github.com/loom-community/loom-code/releases/tag/v0.1.1) | [loom-code guide](https://loom-community.github.io/docs/loom-code/) |
| [loom-agent](https://github.com/loom-community/loom-agent) | Multi-endpoint personal agent with a LOOM governance kernel | P6 stage: P2 runtime boundary enforced; route-only relay, approval-card/proactive-reach accounting, and export/trust-report modules implemented with tests. Feishu, DingTalk, IMAP, and local ICS calendar connectors exist but are off by default, verified only against fake CLIs and local fixtures; real-tenant and real-phone validation still pending. | Not published to npm or PyPI | [loom-agent guide](https://loom-community.github.io/docs/loom-agent/) |
| [loomia](https://github.com/loom-community/loomia) | Hand-written LLM education project with a tiny PyTorch model core | About 3.2M parameters; model core under 400 lines | `pip install -e .` from source | [loomia guide](https://loom-community.github.io/docs/loomia/) |
| [loomia-train](https://github.com/loom-community/loomia-train) | Training companion for loomia data, pretraining, SFT, PEFT, RL, and weights | Trainings 01–05 (pretraining, SFT, LoRA, Adapter/Prefix, RL), `chat.py` weight comparison, and SFT filtering implemented and tested on an RTX 3090; RL generalization remains weak | `pip install -e . --no-deps` from source | [loomia-train guide](https://loom-community.github.io/docs/loomia-train/) |
| [docs](https://github.com/loom-community/docs) | Bilingual tutorial site for the LOOM ecosystem | Published site | — | [Open the site](https://loom-community.github.io/docs/) |

`loom`, `loom-code`, `loomia`, and `loomia-train` are Apache-2.0, `loom-agent` is GPL-3.0, and `docs` contains the bilingual tutorials and guides. The projects do not share a single release or package lifecycle.

## 中文简介

LOOM Community 构建治理型 Agent 的开源工具，让行为可检查、可审批、有边界。

- **可重放**：保留运行所需的决定、工具调用和副作用，支持重放与审计。
- **可门禁**：高风险写入、删除和网络动作经过审批，并绑定将要执行的确切参数。
- **有预算**：token、时间和工具调用受硬上限约束。

- `loom` 是极简可扩展的 Agent 运行时。`loom-runtime 0.0.12` 已发布到 PyPI，包含 MCP stdio 错误修复与 multiagent teams 扩展。
- `loom-code` 是治理型 Rust 编程智能体。[v0.1.1](https://github.com/loom-community/loom-code/releases/tag/v0.1.1) 已发布 9 个资产，二进制文件和安装包均未签名、未公证。
- `loom-agent` 是带 LOOM 治理内核的多端个人智能体。进度已到 P6：P2 运行时边界已强制执行，仅路由中继、审批卡片/主动触达计量与 export/trust_report 模块均已实现并有测试。飞书、钉钉、IMAP 与本地 ICS 日历连接器已实现但默认关闭，只用假 CLI 和本地夹具验证；真实租户与真机验证仍待完成，尚未发布到 npm 或 PyPI。
- `loomia` 是手写 LLM 教学项目，核心模型不到 400 行，约 3.2M 参数。
- `loomia-train` 是 loomia 的训练配套仓，训练 01–05（预训练、SFT、LoRA、Adapter/Prefix、RL）、`chat.py` 权重对比与 SFT 数据过滤均已实现并在 RTX 3090 上实测；RL 泛化仍弱。

各项目的许可证和发布周期独立。使用指南见[双语教程站](https://loom-community.github.io/docs/zh/)。

## Contributing

Issues and discussions are welcome in each project repository. Check the repository README for its current development instructions and license.
