<p align="center">
  <img src="assets/loom-icon.png" alt="LOOM logo" width="160" />
</p>

<h1 align="center">LOOM</h1>

<p align="center">
  <strong>Governed agents you can replay, gate, and budget.</strong><br />
  可重放、可门禁、有预算的治理型 Agent。
</p>

LOOM Community is the maintenance home for the LOOM family of open-source agent projects. We build agents whose actions can be inspected, approved, and bounded — not just prompted and hoped for.

The name comes from weaving: the **warp** is the deterministic workflow that holds the structure, and the **weft** is the agent's dynamic execution threading through it. Governance decides where the weft may pass, and how far.

## Principles

- **Replayable** — A journal records decisions, tool calls, and side effects, so runs can be replayed, audited, and rolled back.
- **Gateable** — Writes, deletions, and network actions are approved by risk tier, and the parameters approved are exactly the parameters executed.
- **Budgeted** — Tokens, time, and tool calls run under hard limits. When a limit is hit, the agent stops in a structured way instead of running away.

## Projects

| Project | What it is | Status |
| --- | --- | --- |
| [loom](https://github.com/loom-community/loom) | A minimal, extensible agent runtime framework (Python, package `loomai`) | Active development; P0 hardening in progress; not yet published to PyPI |
| [loom-agent](https://github.com/loom-community/loom-agent) | A personal agent application built on LOOM governance | Design complete; implementation queued |
| [loom-code](https://github.com/loom-community/loom-code) | A coding agent application (TypeScript + Ink + Bun) sharing the LOOM governance spec | Design complete; implementation queued |

`loom` provides the runtime and the shared governance semantics — journal, policy, and budget. `loom-agent` and `loom-code` are sibling applications on top of those semantics, for personal work and for coding. Each project evolves in its own repository; this organization keeps them maintained together.

## 中文简介

LOOM Community 是 LOOM 系列开源 Agent 项目的维护社区。我们做的不是“提示词驱动、听天由命”的 Agent，而是行为可检查、可审批、有边界的治理型 Agent：运行过程有 journal 可重放审计，写、删、网络等动作按风险分级门禁审批，token、时间与工具调用有硬预算上限。

旗下三仓：`loom` 是极简可扩展的 Agent 运行时框架（Python，包名 `loomai`，P0 加厚中，尚未发布到 PyPI）；`loom-agent` 是个人 Agent 应用，`loom-code` 是编码 Agent 应用（TypeScript + Ink + Bun），两者设计已完成、实施排队中。框架提供 journal / policy / budget 的共享治理语义，两个应用同级并行、各自独立演进。

## Contributing

Issues and discussions are welcome in each project repository. Projects in this organization are licensed under Apache-2.0 unless noted otherwise in the repository.
