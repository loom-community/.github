<p align="center">
  <img src="assets/loom-icon.png" alt="LOOM logo" width="160" />
</p>

<h1 align="center">LOOM</h1>

<p align="center">
  <strong>Governed agents you can replay, gate, and budget.</strong><br />
  可重放、可门禁、有预算的治理型 Agent。
</p>

LOOM Community builds open-source tools for governed agents whose actions can be inspected, approved, and bounded.

## Principles

- **Replayable** — Runs preserve the decisions, tool calls, and side effects needed for replay and audit.
- **Gated** — Risky writes, deletions, and network actions pass approval gates with the exact parameters that will execute.
- **Budgeted** — Tokens, time, and tool calls run under hard limits.

## Projects

| Project | One-line description | Status | Install | Documentation |
| --- | --- | --- | --- | --- |
| [loom](https://github.com/loom-community/loom) | Minimal extensible agent runtime (`loom-runtime`, import `loom`) | `0.0.5` released | `pip install loom-runtime` | [Bilingual docs](https://loom-community.github.io/docs/) |
| [loom-code](https://github.com/loom-community/loom-code) | Governed Rust coding agent | `v0.1.0` GitHub Release; install packages in development | See the [release](https://github.com/loom-community/loom-code/releases/tag/v0.1.0) | [loom-code guide](https://loom-community.github.io/docs/loom-code/) |
| [loom-agent](https://github.com/loom-community/loom-agent) | Multi-endpoint personal agent with a LOOM governance kernel | In development; P2 governance injection in progress | Not published to npm or PyPI | [loom-agent guide](https://loom-community.github.io/docs/loom-agent/) |
| [docs](https://github.com/loom-community/docs) | Bilingual tutorial site for the LOOM ecosystem | Published site | — | [Open the site](https://loom-community.github.io/docs/) |

`loom` is Apache-2.0, `loom-code` is Apache-2.0, `loom-agent` is GPL-3.0, and `docs` contains the bilingual tutorials and guides. The projects do not share a single release or package lifecycle.

## 中文简介

LOOM Community 构建治理型 Agent 的开源工具，让行为可检查、可审批、有边界。

- **可重放**：保留运行所需的决定、工具调用和副作用，支持重放与审计。
- **可门禁**：高风险写入、删除和网络动作经过审批，并绑定将要执行的确切参数。
- **有预算**：token、时间和工具调用受硬上限约束。

上表中的 `loom` 是已发布 `0.0.5` 的极简可扩展运行时，`loom-code` 是已发布 v0.1.0 的治理型 Rust coding agent，`loom-agent` 仍在开发且 P2 治理注入进行中，`docs` 是双语教程站。各仓库的许可证和发布周期独立。

## Contributing

Issues and discussions are welcome in each project repository. Check the repository README for its current development instructions and license.
