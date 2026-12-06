# Codex Orchestrator

> **Low-token Architect + Fast Tiered Local Codex Worker** — Let your primary AI agent plan, enforce guardrails, and review real output quality while local `codex exec` handles heavy implementation, batch runs, testing, and long GPU jobs in the background.

[中文文档](./README.zh-CN.md)

[![Agent Skills](https://img.shields.io/badge/Standard-Agent%20Skills-2563EB)](#install)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin%20Ready-0F766E)](#install)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

---

## Why This Exists

If you use a strong primary coding agent (e.g., **Antigravity / Gemini**, **Claude Code**, or **Cursor**) alongside a **local Codex CLI** subscription, two problems show up immediately:

1. **Primary-agent quota burns fast** when it writes boilerplate, debugs multi-file edits, or babysits long-running builds/ML jobs by polling logs.
2. **Naive `codex exec` delegation is painfully slow** when Codex defaults to `high` reasoning on simple tasks, scans the whole repo unnecessarily, or writes 150-line hash-snapshot scripts just to verify a read-only folder.

**Codex Orchestrator** turns that into a crisp, battle-tested division of labor:

```mermaid
flowchart LR
    A["Primary Agent<br/>(Architect & Reviewer)"] -->|"1. Pick Tier + Tight Brief"| B["Local codex exec<br/>(Background + Live Log)"]
    B -->|"2. Zero-Token Async Wait"| A
    B -->|"3. Factual summary.md +<br/>Whitelisted JSON"| A
    A -->|"4. Spot-Check Real Quality<br/>& git diff"| C["Commit / Tag or<br/>codex exec resume"]
```

### Key Features

- **4-Tier Dynamic Effort & Speed Routing** — Automatically picks the fastest safe tier before writing a single line of brief:

| Tier | Execution / Flags | When to Use |
| --- | --- | --- |
| **Direct (No Codex)** | Primary agent runs directly | 1-command tasks: `git commit/tag`, single CLI/test run, copying a few files, 1–5 line edits |
| **`low` + Fast** | `-c model_reasoning_effort="low" -c service_tier="fast"` | Multi-step batch pipelines, bulk file staging + manifests, running suites + factual JSON stats |
| **`medium` + Fast** *(Default)* | `-c model_reasoning_effort="medium" -c service_tier="fast"` | Feature dev, templates, data cleaning/indexing scripts, unit tests, localized fixes |
| **`high` (Standard)** | `-c model_reasoning_effort="high"` | **Sparingly — complex/high-risk only**: cross-module refactors, multi-GPU training/decoding cores, deep debugging |

- **Fast Mode + Low Verbosity Built-In** — Uses `-c service_tier="fast"` (2x speed) on `low`/`medium` and `-c model_verbosity="low"` (plus `--ephemeral` for one-shot batch runs).
- **Anti-Over-Engineering Guardrails** — Names exact target files, replaces custom full-tree hash scripts with `git status --short`, enforces a strict JSON key whitelist, scopes unit tests to modified modules, and bans detached `nohup &` workers.
- **Strict Quality Separation** — Codex outputs **purely factual** metrics, exceptions, and artifact paths (no self-congratulatory "looks great" summaries); the primary agent personally audits real outputs and `git diff`.
- **Cheap Rework via `codex exec resume --last`** — Small follow-up fixes reuse Codex's warm context instead of paying cold-start repo re-reads.
- **Zero-Token Waiting + Live Log Visibility** — Redirects Codex stdout/stderr to a clickable live log file and waits reactively without polling.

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
- A Git workspace is recommended for clean branch isolation (`git status --short`, no auto-commits).

---

## Usage Examples

Once installed, simply ask your primary agent:

- *"Design the migration plan first, then delegate implementation and unit tests to Codex in the background."*
- *"Run a `low + fast` Codex batch job on these 50 files and export a factual stats JSON for me to review."*
- *"Review Codex's factual summary and `git diff`; if anything looks off, resume Codex to fix it."*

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
│           └── brief_template.md                   # Lean, anti-bloat Codex task brief template
├── README.md
├── README.zh-CN.md
└── LICENSE
```

## License

[MIT](./LICENSE)
