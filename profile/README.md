<p align="center">
  <img src="assets/loom-icon.png" alt="LOOM logo" width="160" />
</p>

<h1 align="center">LOOM</h1>

<p align="center">
  <strong>Loop Orchestration &amp; Operations Management</strong><br />
  Governed agents you can replay, gate, and budget.<br />
  可重放、可门禁、有预算的治理型 Agent。
</p>

English | [简体中文](#中文简介)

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
| [loom](https://github.com/loom-community/loom) | Minimal extensible agent runtime (`loom-runtime`, import `loom`) | `0.0.13` on PyPI: runtime-enforced self-modification boundary (`loom.workflow.governance`), MCP/Skills, multiagent teams, Studio | `pip install loom-runtime` | [Bilingual docs](https://loom-community.github.io/docs/) |
| [loom-code](https://github.com/loom-community/loom-code) | Governed Rust coding agent | `v0.1.1` released with nine assets. Binaries and installers are unsigned and unnotarized; Windows/Linux real-device installation is unverified. | [Download v0.1.1](https://github.com/loom-community/loom-code/releases/tag/v0.1.1) | [loom-code guide](https://loom-community.github.io/docs/loom-code/) |
| [loom-agent](https://github.com/loom-community/loom-agent) | Multi-endpoint personal agent with a LOOM governance kernel | In development. P2 runtime boundary enforced; route-only relay, approval-card/proactive-reach accounting, and export/trust-report modules implemented with tests. Feishu, DingTalk, IMAP, and local ICS connectors are off by default and verified only against fake CLIs and local fixtures; real-tenant and real-phone validation pending. | Not published to npm or PyPI | [loom-agent guide](https://loom-community.github.io/docs/loom-agent/) |
| [loom-evolve](https://github.com/loom-community/loom-evolve) | Governed scaffold evolution engine (RSI experiments) | `0.0.1`, experimental and not on PyPI. Real-model experiments produced negative results, preserved in `evidence/`; promotion always needs a named human. | From source (`uv sync --extra dev`) | [RSI guide](https://loom-community.github.io/docs/extensions/rsi/) |
| [loomia](https://github.com/loom-community/loomia) | Hand-written LLM education project with a tiny PyTorch model core | `0.1.0`; about 3.2M parameters, model core under 400 lines. Trained weights are not published yet. | `pip install -e .` from source | [loomia guide](https://loom-community.github.io/docs/loomia/) |
| [loomia-train](https://github.com/loom-community/loomia-train) | Training companion for loomia: data, pretraining, SFT, PEFT, RL, weights | `0.1.0`; trainings 01–05 (pretraining, SFT, LoRA, Adapter/Prefix, RL), `chat.py` weight comparison, and SFT filtering implemented and tested, including RTX 3090 runs; RL generalization remains weak. | `pip install -e . --no-deps` from source | [loomia-train guide](https://loom-community.github.io/docs/loomia-train/) |
| [docs](https://github.com/loom-community/docs) | Bilingual tutorial site for the LOOM ecosystem | Published on GitHub Pages | — | [Open the site](https://loom-community.github.io/docs/) |

`loom`, `loom-code`, `loom-evolve`, `loomia`, and `loomia-train` are Apache-2.0; `loom-agent` is
GPL-3.0-only; `docs` holds the bilingual tutorials and guides. The projects do not share a single
release or package lifecycle.

## Getting started

```bash
pip install loom-runtime            # the runtime: import loom
```

For a governed coding agent, download a `loom-code` release binary and verify its SHA-256 before
running it. For the teaching track, start with `loomia` (the model) and `loomia-train` (training).
Every repository README is bilingual and states its own install steps, status, and limits.

## 中文简介

**LOOM** 是 **Loop Orchestration & Operations Management**（循环编排与运行管理）的缩写。像织机
织布一样，LOOM 把 Agent 运行（纬线）编织进确定性的 workflow 结构（经线）：经线固定且可检查，
纬线在其中穿行并产出结果。

LOOM Community 构建治理型 Agent 的开源工具，让行为可检查、可审批、有边界。

### 原则

- **可重放**：保留运行所需的决定、工具调用和副作用，支持重放与审计。
- **可门禁**：高风险写入、删除和网络动作经过审批，并绑定将要执行的确切参数。
- **有预算**：token、时间和工具调用受硬上限约束。

### 项目

| 项目 | 一句话说明 | 状态 | 安装 | 文档 |
| --- | --- | --- | --- | --- |
| [loom](https://github.com/loom-community/loom) | 极简可扩展 Agent 运行时（包名 `loom-runtime`，导入 `loom`） | PyPI 上的 `0.0.13`：运行时强制的自修改边界（`loom.workflow.governance`）、MCP/Skills、多智能体团队、Studio | `pip install loom-runtime` | [中文文档](https://loom-community.github.io/docs/zh/) |
| [loom-code](https://github.com/loom-community/loom-code) | 治理型 Rust coding agent | `v0.1.1` 已发布 9 个资产；二进制与安装包未签名、未公证，Windows/Linux 真机安装未验证。 | [下载 v0.1.1](https://github.com/loom-community/loom-code/releases/tag/v0.1.1) | [loom-code 指南](https://loom-community.github.io/docs/zh/loom-code/) |
| [loom-agent](https://github.com/loom-community/loom-agent) | 带 LOOM 治理内核的多端 personal agent | 开发中。P2 运行时边界已强制执行；仅路由中继、审批卡片/主动触达计量、export/trust_report 模块均已实现并有测试。飞书、钉钉、IMAP 与本地 ICS 连接器默认关闭，只用假 CLI 与本地夹具验证；真实租户与真机验证待完成。 | 未发布到 npm 或 PyPI | [loom-agent 指南](https://loom-community.github.io/docs/zh/loom-agent/) |
| [loom-evolve](https://github.com/loom-community/loom-evolve) | 受治理的 scaffold 进化引擎（RSI 实验） | `0.0.1`，实验性质，未上 PyPI。真实模型实验为阴性结果，如实保存在 `evidence/`；晋升必须具名人工审批。 | 源码安装（`uv sync --extra dev`） | [RSI 指南](https://loom-community.github.io/docs/zh/extensions/rsi/) |
| [loomia](https://github.com/loom-community/loomia) | 手写 LLM 教学项目，极小 PyTorch 模型本体 | `0.1.0`；约 3.2M 参数，核心不到 400 行。训练好的权重尚未发布。 | 源码 `pip install -e .` | [loomia 指南](https://loom-community.github.io/docs/zh/loomia/) |
| [loomia-train](https://github.com/loom-community/loomia-train) | loomia 的训练配套：数据、预训练、SFT、PEFT、RL、权重 | `0.1.0`；训练 01–05（预训练、SFT、LoRA、Adapter/Prefix、RL）、`chat.py` 权重对比与 SFT 数据过滤均已实现并测试，含 RTX 3090 实测；RL 泛化仍弱。 | 源码 `pip install -e . --no-deps` | [loomia-train 指南](https://loom-community.github.io/docs/zh/loomia-train/) |
| [docs](https://github.com/loom-community/docs) | LOOM 生态双语教程站 | 已发布在 GitHub Pages | — | [打开站点](https://loom-community.github.io/docs/zh/) |

`loom`、`loom-code`、`loom-evolve`、`loomia`、`loomia-train` 为 Apache-2.0，`loom-agent` 为
GPL-3.0-only，`docs` 存放双语教程与指南。各项目的许可证和发布周期独立。

### 从哪里开始

```bash
pip install loom-runtime            # 运行时：import loom
```

想要治理型 coding agent，下载 `loom-code` 的 Release 二进制并先校验 SHA-256 再运行。想走教学
路线，从 `loomia`（模型本体）与 `loomia-train`（训练）开始。每个仓库的 README 都有中英两版，
并写明各自的安装步骤、状态与边界。

## Contributing / 参与贡献

Issues and discussions are welcome in each project repository. Check the repository README for its current development instructions and license.

欢迎在各项目仓库提 issue 与讨论。开发说明与许可证以各仓库 README 为准。
