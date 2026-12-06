---
name: codex-orchestrator
description: >-
  Orchestrate local Codex CLI (`codex exec`) as the heavy-lifting implementation worker while
  the primary agent acts as a low-token architect, planner, and quality reviewer. Use when the
  user wants the primary agent to plan, write strict task briefs, and audit quality while
  delegating coding, refactoring, batch runs, testing, or GPU experiments to Codex in the
  background with 4-tier dynamic speed routing, fast mode, and live log visibility.
---

# Codex Orchestrator (Architect Plans & Reviews, Codex Implements)

Use this workflow when your **primary AI agent plans, sets guardrails, and audits quality**, while **local `codex exec` handles heavy implementation, batch execution, testing, and debugging** in the background.

## Core Principles

1. **Strict Role Separation**:
   - **Primary Agent (Architect & Quality Reviewer)**: Minimal read-only reconnaissance, align requirements, select the right execution tier, write a tight task brief, and **personally audit real quality** (spot-checking raw outputs, visuals, diffs, or semantic decisions).
   - **Codex (Executor)**: Implements code, runs pipelines/tests, and delivers **purely factual** artifacts (exact counts, error/exception items, file paths—**no subjective quality verdicts**). Never build unrequested extra audit scaffolding.
2. **Zero-Token Waiting (Never Poll)**:
   - Launch `codex exec` asynchronously with stdout/stderr redirected to a live log file and a long notification timeout, expose clickable `file://` links to the brief and live log, and **end the turn with no further tool calls**.
3. **Minimal Context Burn on Review**:
   - Read only concise deliverables (`summary.md`, `-o <task>_codex_last.md`, small whitelisted JSON stats) plus targeted spot-checks of real outputs; never dump full `<task>_codex.log` unless Codex failed or exited suspiciously fast.

---

## Workflow

### Step 1: Minimal Reconnaissance & Alignment
- Inspect only what is needed to eliminate ambiguity (directory layout, exact target files, environment paths, constraints). Ask the user first when design decisions or red lines are unclear.

### Step 2: Choose Execution Tier, Model & Write Brief
Pick the tier **before** writing a brief (skip Codex completely for trivial 1-command jobs; reserve `high` strictly for genuinely complex tasks):

| Tier | Execution / CLI Flags | When to Use |
| --- | --- | --- |
| **Direct (No Codex)** | Primary agent runs directly (no brief, no `codex exec`) | 1-command or tiny edits: `git commit/tag/status`, one CLI/test/replay run, copying a few files, quick read-only checks, or 1–5 line doc/config tweaks. |
| **`low` + Fast** | `-c model_reasoning_effort="low" -c service_tier="fast"` | Multi-step batch/mechanical runs with fixed specs: batch pipelines, bulk staging + manifest generation, running test suites + factual stats JSON. |
| **`medium` + Fast** *(Default)* | `-c model_reasoning_effort="medium" -c service_tier="fast"` | Default Codex workhorse for well-specified coding: feature dev, template/renderer upgrades, data indexing/dedup/cleaning scripts, unit tests, localized bug fixes, routine migrations. |
| **`high` (Standard)** | `-c model_reasoning_effort="high"` | **Use sparingly — complex/high-risk only**: cross-module core architecture refactors, complex multi-GPU training/decoding algorithms, or deep debugging across tightly coupled modules. |

- **Model routing**: Omit `-m` to use `~/.codex/config.toml` defaults, or pass `-m <model>` per task when you maintain separate models for general engineering vs. specialized domains/fine-tuning.
- **Anti-bloat speed rules**:
  - Always pass `-c model_verbosity="low"` (and `--ephemeral` for one-shot batch jobs that won't need `resume`).
  - Name the **exact target files/functions** in the brief; forbid full-repo exploratory scans and custom full-directory hash-snapshot scripts (use `git status --short` + single-file `sha256sum` instead).
  - Specify a **minimal JSON key whitelist**, scope unit tests to the modified module unless touching shared interfaces, and require smoke-testing 1–2 items before paid batch API runs.
- **Direct** tasks: execute immediately and skip Steps 3–5.
- **Delegated** tasks: save a self-contained brief at `<scratch>/<task>_brief.md` following [references/brief_template.md](./references/brief_template.md).

### Step 3: Launch (or Resume) `codex exec` in the Background
```bash
codex exec -C <workdir> \
  -c model_reasoning_effort="medium" \
  -c service_tier="fast" \
  -c model_verbosity="low" \
  --skip-git-repo-check \
  --dangerously-bypass-approvals-and-sandbox \
  -o <scratch>/<task>_codex_last.md - \
  < <scratch>/<task>_brief.md \
  > <scratch>/<task>_codex.log 2>&1
```
- **Small follow-up / rework**: Prefer `codex exec resume --last` (with the same `-c` flags and a short follow-up prompt) instead of starting a cold session from scratch.
- **Async timeouts**: Wait ~5s before backgrounding (catches immediate CLI/flag errors), and set notification timeout to ~30 min for coding/batch jobs or 90–120 min for multi-hour GPU runs.

### Step 4: Expose Links & Go Silent
State the selected tier/model, share clickable links to `<task>_brief.md`, `<task>_codex.log`, and the target output directory, list 3–4 key rules, and **stop calling tools** until notified.

### Step 5: Handle Wakeup Notifications
- **Still running (timeout check-in)**: Run one lightweight `tail -n 30 <scratch>/<task>_codex.log` (plus `nvidia-smi` for GPU jobs), send a 2–4 line progress update, and go silent again.
- **Finished**: If a heavy job exited in < 2 min, check `<task>_codex_last.md` and log tail for auth/config/OOM errors or refusals. Otherwise read factual deliverables (`summary.md` / whitelisted JSON), **personally spot-check real output quality & `git diff`**, then commit/tag or plan the next step.
- **Cancelled mid-run**: Kill the background task and verify no detached child or GPU processes remain.
