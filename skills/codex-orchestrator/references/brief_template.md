# Codex Task Brief Template (Token-Minimal Worker)

Use this concise structure for `<scratch>/<task>_brief.md` (keep the brief short, ≤40 lines, and packed with exact paths):

```markdown
# Task Brief: <Concise Task Title>

## 1. Goal & Scope
- Target directory: `<workdir / isolated output dir>`
- Git policy (when editing a repo): Do **NOT** auto-commit; leave zero `__pycache__` / `.pyc` files.

## 2. Hard Red Lines & Token-Minimal Rules
1. Never modify `<read-only protected paths>`; do not touch unrelated modules or frozen eval sets.
2. **Zero polling loops (biggest token saver)**:
   - Run commands **synchronously in the foreground**. For parallel subtasks, block in ONE command (`cmd1 & p1=$!; cmd2 & p2=$!; wait $p1 $p2`), **NEVER** background workers and poll `progress`/`tail`/`ps` across repeated turns.
   - If using **Write-Then-Run**: write the script + run a 1–2 item smoke test and **exit immediately**; the full long run will be executed externally at 0 Codex tokens.
3. **Minimize turns and terminal context**:
   - Read ONLY the exact files/slices listed below—never scan unrelated directories;
   - Chain related shell commands with `&&` to avoid fragmented turns;
   - Redirect verbose install/test/training logs to files (`> xxx.log 2>&1`) and print only compact status lines or `tail -n 20`—never dump huge JSONs or raw logs to stdout;
   - Never build unrequested audit or full-tree hash-snapshot scripts (use `git status --short` + single-file `sha256sum` if needed).
4. **Cost & fault safety**: Smoke-test 1–2 items before paid API/bulk runs; stop on unexpected errors instead of blind retries.
5. **Compact factual output only**: Report counts, errors, and artifact paths—no subjective quality verdicts; keep final reply ≤10 lines.

## 3. Environment & Exact Targets
- Python / runtime: `<python path>`; env vars: `<e.g., PYTHONDONTWRITEBYTECODE=1 HF_HUB_OFFLINE=1>`
- Exact writable files: `<file/function paths>`; read-only inputs: `<exact absolute paths>`

## 4. Technical Requirements
1. <Clear, unambiguous implementation/execution steps and edge cases>

## 5. Required Verification & Minimal Deliverables (write under `<output dir>`)
1. Verification: `<scoped module tests or smoke command; full suite only if shared interfaces changed>`
2. `summary.md` (**≤30 lines**, purely factual): modified files, `git status`, key counts, artifact paths.
3. `<stats>.json` (**strictly these top-level keys only; no raw large objects**): `<key whitelist>`.
```
