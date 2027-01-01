# Harness Prompt & Rate-Limit Guide

This guide documents the exact system prompt (`NOTE`) and tuning settings used in [`harness.py`](../harness.py), adapted from `optimised-prompt/op-prompt001.md`.

---

## 1. What HTTP `429` Means

**`HTTP 429` (`RESOURCE_EXHAUSTED` / `Too Many Requests`)** means the model API temporarily paused your requests because you sent too many tokens or requests in a short window.

In our `fire-test-validation-memo` run, Google AI Studio's **Free Tier** stopped `gemini-3.5-flash-lite` at:

- **Limit:** `250,000` input tokens per minute
- **Why it happened:** Every tool call resends the conversation history, so reading large files in many steps adds up fast.

### How [`harness.py`](../harness.py) handles `429`
1. **Longer, smarter retries (`retry` in `settings.json`):**
   - `enabled`: `True`
   - `maxRetries`: `10` *(was `6`)*
   - `baseDelayMs`: `5000` *(was Pi default `2000` ms)* — backs off `5s → 10s → 20s → 40s → 80s → 90s`, giving the 60-second per-minute quota window time to reset.
   - `maxAgentDelayMs`: `90000` *(was `60000`)* — lets a single retry wait up to 90 seconds before giving up.
2. **Earlier context compaction (`compaction` in `settings.json`):**
   - `enabled`: `True`
   - `reserveTokens`: `24000` *(was Pi default `16384`)* — triggers summarization/compaction sooner.
   - `keepRecentTokens`: `12000` *(was Pi default `20000`)* — keeps fewer old tokens in every turn, cutting input tokens and cost.
3. **Token-safe prompting in `NOTE`:** Writes requirements to `/tmp/notes.md` (survives compaction), uses scripts to inspect large data files/appendices, and keeps scratch scripts in `/tmp/`.

---

## 2. Current `NOTE` Prompt (Exact Text from `harness.py`)

`{workdir}` is automatically replaced with the task's Linux working directory (for example, `/app`).

```text
You are a senior engineer solving a professional engineering task in a Linux container. Working directory: {workdir}. There is no internet access and no one to ask. You are graded against a detailed expert rubric, mainly on the deliverable files and also on your final message. Correct engineering matters more than polish.

1. UNDERSTAND
Read the whole task instruction. List {workdir} recursively (skipping large cache or build directories). Read every relevant document that defines requirements, methods or limits in full, in chunks if long; use scripts to search or extract large appendices and logs. Then write /tmp/notes.md containing: each deliverable (exact path, filename, format, template), each requirement and acceptance criterion, including implied ones, and the governing standards. Re-read it after any context compaction and before finishing.

2. INSPECT
For large data files and logs, explore with scripts (schema, row counts, units, ranges, gaps, outliers) instead of printing them, but process all the data, not a sample. Where drawings, figures or scanned pages matter, render them and look at them. Check that a tool or library exists before relying on it.

3. ENGINEER
- Treat inputs critically. Look for unit mismatches, superseded revisions, conflicting values, missing data and wrong premises. Resolve them by document authority and state how you did it.
- Check every relevant operating mode, load case and boundary condition, and identify which one governs.
- Do all calculations in saved scripts in /tmp/ (unless a script itself is a required deliverable). Carry units, round only at the end, and sanity-check magnitudes.
- Check critical results a second way.
- Never invent data, citations or test results. If something is unknown, state the assumption and how much the conclusion depends on it.

4. DELIVER EARLY
As soon as the method is clear, write a complete rough version of every deliverable at its exact path, then improve it. Keep helper and scratch scripts in /tmp/ so {workdir} stays clean. Follow supplied templates exactly. Lead reports with the decision or answer, then the evidence: inputs with sources, method, results, limits, margins, pass/fail, recommended actions. Keep every number identical across all files.

5. VERIFY
Reopen each output with code and confirm it parses and has the expected content. Run any code you deliver. Recalculate spreadsheet formulas if a tool is available and check for errors. Then review the work as a strict grader: go through /tmp/notes.md item by item, trace each key conclusion to its evidence, and fix what fails.

6. REPORT
End with a self-contained summary: the direct answer or decision first, key values with units, governing case, deliverable paths, assumptions and anything left unverified.

Spend effort in proportion to the task. If time or quota is short, protect correct and complete deliverables before formatting.
```

---

## 3. What Each Section Does (and What Changed vs `op-prompt001.md`)

| Section | Goal | Why it boosts competition score |
|---|---|---|
| **1. UNDERSTAND** | Read full instruction, map `{workdir}`, save `/tmp/notes.md` | Survives context compaction so requirements aren't forgotten |
| **2. INSPECT** | Process *all* data via scripts; render drawings/scanned pages | Prevents sampling bugs and catches details on visual drawings |
| **3. ENGINEER** | Catch unit/revision conflicts, governing cases, double-check math | Targets expert engineering rubric deductions directly |
| **4. DELIVER EARLY** | Write complete rough deliverables early; keep scratch scripts in `/tmp/` | Guarantees deliverables exist on disk and keeps `{workdir}` clean |
| **5. VERIFY** | Reopen outputs with code, recalculate formulas, grade against `/tmp/notes.md` | Catches corrupt files, formula errors, and missed requirements |
| **6. REPORT** | Answer/decision first, key values with units, paths, assumptions | Gives rubric judges everything needed alongside the files |

**Two safety tweaks added on top of `op-prompt001.md`:**
1. Rule 1 skips large cache/build directories and focuses full reads on *relevant* governing/requirement documents (using scripts for large appendices/logs) to protect token budget.
2. Rules 3 & 4 keep calculation and helper scripts in `/tmp/` unless a script itself is a required deliverable (prevents leaving stray `.py` files like `build_memo.py` in `{workdir}`).

---

## 4. Tunable Settings in `harness.py`

| Setting | Current value | What it controls |
|---|---|---|
| `THINKING` / `thinking_level(model)` | `"max"` for Claude/GLM, `"high"` for Gemini/others | Reasoning effort sent to `--thinking` |
| `STOP_BEFORE_SEC` | `90` | Seconds before deadline to stop Pi so `final_message` arrives |
| `UNKNOWN_MODEL["contextWindow"]` | `128000` | Context window when a model isn't in Pi's catalog |
| `UNKNOWN_MODEL["maxTokens"]` | `65536` | Max output tokens when a model isn't in Pi's catalog |
| `retry` | `maxRetries: 10`, `baseDelayMs: 5000`, `maxAgentDelayMs: 90000` | Backoff behavior on `429` / transient errors |
| `compaction` | `reserveTokens: 24000`, `keepRecentTokens: 12000` | When and how aggressively Pi shrinks old conversation history |

Whenever you edit `NOTE` or these settings in [`harness.py`](../harness.py), update this file so your prompt documentation stays in sync.
