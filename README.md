# Codex Orchestrator

> **Low-Token Architect + Token-Minimal Local Codex Worker** — Let your primary AI agent plan, enforce guardrails, and review real output quality while local `codex exec` handles coding, batch scripts, testing, and GPU experiments at minimum token cost.

[中文文档](./README.zh-CN.md)

[![Agent Skills](https://img.shields.io/badge/Standard-Agent%20Skills-2563EB)](#install)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin%20Ready-0F766E)](#install)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

![Codex Orchestrator Workflow](./assets/workflow.svg)

---

## Why This Exists

If you pair a strong primary coding agent (e.g., **Antigravity / Gemini**, **Claude Code**, or **Cursor**) with a **local Codex CLI** subscription, two quota drains show up immediately:

1. **Primary-agent context burns fast** when it self-writes long scripts/refactors (>20 lines) or babysits long builds/ML runs by polling logs.
2. **Codex quota drains unnecessarily** when it uses `fast` tier (2× quota burn), defaults to `high` reasoning on routine scripts, polls its own background Python workers across 50+ turns, or dumps noisy logs/full-repo scans into stdout.

**Codex Orchestrator** turns that into a lean, battle-tested division of labor that cuts token usage on **both** sides without hurting execution quality.

### Key Features

- **5-Mode Cost-Aware Routing (Standard Tier Only — Never `fast` by Default)**:

| Mode / Tier | Execution / Flags | When to Use |
| --- | --- | --- |
| **Direct (No Codex)** | Primary agent runs directly | 1–3 commands, `≤20`-line hotfixes/config tweaks, running an existing script, `git` ops. **Never** new scripts or `>20`-line edits. |
| **Write-Then-Run** *(Best for long GPU/API runs)* | Codex (`low`/`medium`, standard tier) writes + 1–2 item smoke test → exits → primary agent runs full script directly | Any multi-minute/multi-hour GPU inference/training or batch API sweep (**0 Codex tokens during the long run**). |
| **`low` (Standard)** *(Default for scripts/batch)* | `-c model_reasoning_effort="low" -c model_verbosity="low"` | Straightforward scripts, adapters, data prep, test suites, factual summaries. |
| **`medium` (Standard)** *(Default for coding)* | `-c model_reasoning_effort="medium" -c model_verbosity="low"` | Feature dev, unit tests, localized bug fixes, baseline integrations, non-trivial refactors. |
| **`high` (Standard)** | `-c model_reasoning_effort="high" -c model_verbosity="low"` | **Sparingly — complex/high-risk only**: cross-module core refactors, complex multi-GPU/decoding cores, deep debugging. |

- **Zero-Token Long Runs & Zero Polling**: Bans multi-turn polling loops inside Codex (`progress`/`tail`/`ps`). Long jobs either use **Write-Then-Run** (0 Codex tokens during execution) or block synchronously in a single shell `wait`.
- **Primary-Agent Hard Code Ceiling**: Enforces a strict `≤20`-line ceiling on direct primary-agent code edits—no self-coding new scripts or large refactors in a heavy primary context.
- **Anti-Bloat Context Discipline**: Always passes `-c model_verbosity="low"` + `--ephemeral`, names exact target files in concise briefs (≤40 lines), redirects verbose logs to `.log` files, chains shell commands with `&&`, and forbids unrequested full-tree hash-snapshot scripts.
- **Strict Quality Separation**: Codex outputs **purely factual** counts, errors, and artifact paths (`summary.md` ≤30 lines, final reply ≤10 lines); the primary agent personally audits real outputs and `git diff`.

---

## Install

### Option 1: Open Agent Skills CLI (`skills.sh` — Antigravity / Claude Code / Cursor / etc.)

```bash
npx skills add wangsh2002/codex-orchestrator
```

### Option 2: Google Antigravity Native Plugin (`agy`)

```bash
agy plugin install https://github.com/wangsh2002/codex-orchestrator.git
```

### Prerequisites

- Local [Codex CLI](https://github.com/openai/codex) installed and authenticated (`codex --version`).
- A Git workspace is recommended for clean isolation (`git status --short`, no auto-commits).

---

## Usage Examples

Once installed, simply ask your primary agent:

- *"Design the migration plan first, then delegate implementation and unit tests to standard-tier Codex in the background."*
- *"Use Write-Then-Run: have `low`-effort Codex write and smoke-test the batch pipeline, then run the full dataset directly at zero Codex tokens."*
- *"Review Codex's factual summary and `git diff`; if anything looks off, run a short focused Codex fix."*

---

## Repository Layout

```text
codex-orchestrator/
├── plugin.json                                     # Antigravity plugin manifest
├── assets/logo.svg                                 # High-contrast plugin icon
├── skills/
│   └── codex-orchestrator/
│       ├── SKILL.md                                # Core orchestration workflow (Agent Skills standard)
│       └── references/
│           └── brief_template.md                   # Token-minimal Codex task brief template
├── README.md
├── README.zh-CN.md
└── LICENSE
```

## License

[MIT](./LICENSE)
