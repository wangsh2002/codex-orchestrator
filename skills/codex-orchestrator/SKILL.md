---
name: codex-orchestrator
description: >-
  Orchestrate local Codex CLI (`codex exec`) as a lean, token-minimal implementation worker while
  the primary agent acts as a low-token architect, planner, and quality reviewer. Use when the
  user wants the primary agent to plan, write tight task briefs, and audit quality while
  delegating coding, refactoring, batch runs, testing, or GPU experiments to Codex in the
  background with standard-tier cost control, Write-Then-Run execution, and zero-polling live logs.
---

# Codex Orchestrator (Architect Plans & Reviews, Codex Implements at Minimal Token Cost)

Use this workflow when your **primary AI agent plans, sets guardrails, and audits quality**, while **local `codex exec` acts purely as a lean implementation/execution worker** with token consumption minimized as aggressively as possible without compromising correctness.

## Core Principles

1. **Strict Role Separation**:
   - **Primary Agent (Architect & Quality Reviewer)**: Minimal read-only reconnaissance, align requirements, pick the lowest sufficient tier, write a tight task brief (≤40 lines) with exact paths, and **personally audit real quality** (spot-checking raw outputs, visuals, diffs, or semantic decisions).
   - **Primary Agent Hard Code Ceiling (No Self-Coding Bloat)**: NEVER write new scripts or `>20`-line code edits/refactors directly in the primary agent—even to "save a Codex call" or "start faster." Delegate all new scripts and `>20`-line code changes to standard-tier Codex (`low` + `model_verbosity="low"` + `--ephemeral`, Write-Then-Run). Limit direct primary-agent edits strictly to `≤20`-line hotfixes, tiny config/doc tweaks, and brief files.
   - **Codex (Pure Worker)**: Writes/fixes code, executes specified commands, and delivers **purely factual, compact** artifacts (exact counts, error/exception items, file paths—**no prose essays, no subjective quality verdicts, no unrequested scaffolding**).
2. **Minimum-Token Discipline (Hard Constraints)**:
   - **Never use `-c service_tier="fast"`** (2× quota burn). Always use standard tier unless the user explicitly asks for `fast`.
   - **Zero polling loops inside Codex (biggest token saver)**: Codex MUST NEVER spawn background jobs and loop-poll `progress`/`tail`/`ps` across turns. For multi-minute GPU/API/batch runs, use **Write-Then-Run**:
     - **Preferred (0 Codex tokens during execution)**: Have Codex ONLY write + smoke-test (1–2 items) the script and exit; then the **primary agent directly launches the finished script** in the background.
     - **Alternative (when Codex must run it)**: Execute in ONE blocking shell command (`cmd1 & p1=$!; cmd2 & p2=$!; wait $p1 $p2 && python summarize.py`) so Codex sleeps inside the shell instead of burning LLM turns.
   - **Smallest sufficient reasoning effort & low verbosity**: Always pass `-c model_verbosity="low"`. Default to `low` for mechanical/scripting/batch tasks, `medium` for non-trivial coding/debugging, and `high` only for high-risk core refactors.
   - **Keep Codex context tiny**: Give exact file paths/schemas in the brief; instruct Codex to redirect noisy logs (`> run.log 2>&1`), print only compact summaries, batch shell commands with `&&`, read only needed line slices, and never dump large files/JSONs to stdout.
   - **Skip Codex only for tiny jobs**: Only 1–3 direct commands or `≤20`-line hotfixes/config tweaks are run directly by the primary agent; any new script or `>20`-line code change MUST go to Codex.
3. **Zero-Token Waiting & Lean Review (Primary Agent Side)**:
   - Launch `codex exec` (or the finished script) asynchronously with stdout/stderr redirected to a live log file and a long notification timeout, expose clickable `file://` links to the brief and live log, and **end the turn with no further tool calls**.
   - On completion, read only concise deliverables (`summary.md`, `-o <task>_codex_last.md`, small whitelisted JSON stats) plus targeted spot-checks of real outputs; never dump full `<task>_codex.log` unless failed or exited suspiciously fast.

---

## Workflow

### Step 1: Minimal Reconnaissance & Alignment
- Inspect only what is needed to give Codex exact directory layout, target files, entrypoints, and constraints (saving Codex exploratory turns). Ask the user first when design decisions or red lines are unclear.

### Step 2: Choose Execution Mode, Tier & Model
Pick the **cheapest** mode that gets the job done cleanly:

| Tier | Execution / CLI Flags | When to Use |
| --- | --- | --- |
| **Direct (No Codex)** | Primary agent runs directly (no brief, no `codex exec`) | 1–3 commands, `≤20`-line hotfixes/config tweaks, running an already-written script, `git` ops, quick checks. **Never** new scripts or `>20`-line code edits. |
| **Write-Then-Run** *(Best for long GPU/API runs)* | Codex (`low`/`medium`, standard tier) writes + 1–2 item smoke test → exits → primary agent runs full script directly | Any multi-minute/multi-hour batch pipeline, GPU inference/training, or API sweep (**0 Codex tokens during the long run**). |
| **`low` (Standard)** *(Default for scripts/batch)* | `-c model_reasoning_effort="low" -c model_verbosity="low"` | Straightforward scripts, wrappers, adapters, data prep, running test suites, summarizing results. |
| **`medium` (Standard)** *(Default for coding)* | `-c model_reasoning_effort="medium" -c model_verbosity="low"` | Feature dev, unit tests, localized bug fixes, baseline integrations, non-trivial refactors. |
| **`high` (Standard)** | `-c model_reasoning_effort="high" -c model_verbosity="low"` | **Use sparingly — complex/high-risk only**: cross-module core architecture refactors, complex multi-GPU training/decoding cores, deep debugging. |

- **Never pass `-c service_tier="fast"`** unless the user explicitly asks for it.
- **Model routing**: Omit `-m` to use `~/.codex/config.toml` defaults, or pass `-m <model>` per task when you maintain separate models for general engineering vs. specialized domains/fine-tuning.
- **Session lifecycle**: Pass `--ephemeral` by default for one-shot tasks. Only use `codex exec resume --last` for a tiny immediate fix when the prior session was short; if the prior session already accumulated large context, start a **fresh** `--ephemeral` session with a short focused brief instead of re-paying huge prompt context every turn.
- **Delegated brief**: Save a concise self-contained brief (≤40 lines) at `<scratch>/<task>_brief.md` following [references/brief_template.md](./references/brief_template.md) with exact paths so Codex spends zero turns searching.

### Step 3: Launch `codex exec` in the Background
```bash
codex exec -C <workdir> \
  -c model_reasoning_effort="low" \
  -c model_verbosity="low" \
  --ephemeral \
  --skip-git-repo-check \
  --dangerously-bypass-approvals-and-sandbox \
  -o <scratch>/<task>_codex_last.md - \
  < <scratch>/<task>_brief.md \
  > <scratch>/<task>_codex.log 2>&1
```
*(Use `model_reasoning_effort="medium"` when non-trivial coding is required; omit `--ephemeral` only if you expect a quick `resume --last`.)*
- **Async timeouts**: Wait ~5s before backgrounding (catches immediate CLI/flag errors), and set notification timeout to ~30 min for coding/short batch jobs or 90–120 min for long blocking runs.

### Step 4: Expose Links & Go Silent
State the selected tier/model (confirming standard tier, no `fast`), share clickable links to `<task>_brief.md`, `<task>_codex.log`, and the target output directory, list 3–4 key rules, and **stop calling tools** until notified.

### Step 5: Handle Wakeup Notifications
- **Still running (timeout check-in)**: Run one lightweight `tail -n 30 <scratch>/<task>_codex.log` (plus `nvidia-smi` for GPU jobs), send a 2–4 line progress update, and go silent again.
- **Finished**: If a heavy job exited in < 2 min unexpectedly, check `<task>_codex_last.md` and log tail for auth/config/OOM errors or refusals. Otherwise read factual deliverables (`summary.md` / whitelisted JSON), **personally spot-check real output quality & `git diff`**, then decide next step (for **Write-Then-Run**, immediately launch the verified full-run script directly at 0 Codex tokens).
- **Cancelled mid-run**: Kill the background task and verify no detached child or GPU processes remain (or if a pure worker script is already safely running to completion, keep it running under a zero-token shell `wait` instead of discarding progress).
