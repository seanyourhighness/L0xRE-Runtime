---
name: fanout
description: Run parallel KV-prefix-sharing fan-out bursts against a L0xRE server or check server fanout readiness (/fanout [status | [N] <goal>]).
---

# `/fanout` — Parallel Shared-Prefix Fan-Out on L0xRE

Runs `N` concurrent worker requests against a L0xRE `llama-server` while **borrowing one shared KV prefix** (`messages[0]`: system prompt + shared files/contract) across all children, waves, repairs, and judges with zero re-prefill and zero marginal token cost (`L0XRE_SERVER_FANOUT=1`, `L0XRE_SERVER_HOST_SHARE=1`).

## When to use `/fanout` vs multi-turn subagents

- **Use `/fanout` (`scripts/l0xre-fanout.py`)** for single-round or DAG-wave bursts sharing a heavy context prefix: multi-lens code/scene critique + synthesis, strict-JSON extraction, `best-of` candidate tournaments, or truly decoupled independent file/module writes.
- **For 3D scenes, shaders, or visual UI builds:** load any relevant domain skill first (putting key craft rules in `--system-file`), then either (1) **`best-of` complete-scene tournament** (`best-of --n 4` with distinct `--angles`, one complete self-contained file per candidate) or (2) **Build-then-Parallel-Critique** (build a cohesive v1 single-stream, fan out 4 specialist reviewers sharing the full HTML prefix, then apply merged fixes in one pass). Never slice one 3D scene into blind concatenated modules.
- **Do NOT use `/fanout` for:**
  - Tightly coupled spatial/visual/creative builds sliced into blind sub-modules (3D scenes, shaders, games, complex single-page UI layouts) — blind spatial slicing introduces coordinate/ownership seams and heavy serial integration debugging that outweighs parallel decode speed.
  - Iterative `edit -> render/run -> inspect -> polish` loops or short single-file outputs (`<1,500` lines) where a single agent is faster and more cohesive.
- **Use a multi-turn subagent** when each child needs autonomous iterative tool use (browsing, running shell commands, editing different files over multiple turns, or inspecting images).

## Proven high-value patterns

Runnable fixtures and live measurements live in [`examples/fanout/README.md`](../../examples/fanout/README.md):

| Pattern | Command shape |
| --- | --- |
| Multi-lens audit / scene critique + synthesis | `run --context-file <file> --tasks-file audit-tasks.json --synthesize "..."` |
| Strict-JSON extraction | `run --context-file <doc> --schema-file <schema> --strict-json --no-thinking` |
| `best-of` oracle-verified code or full-HTML tournament | `best-of --n 4 --angles "..." --validate-cmd "..." --extract-code` |
| Decoupled 2-wave DAG (`spec -> tests + docs`) | `run --tasks-file dag-tasks.json` (using `depends_on`) |

## Balanced stream guidance & Contract-First rule

- **24 GB+ GPUs (default multi-slot / `--serve 9`):** **`4–8` workers** (`8` recommended max, leaving 1 slot for the orchestrator).
- **12 GB GPUs (`--fanout 4`, 5 slots):** **`2–4` workers** (`4` max, leaving 1 slot for the orchestrator).
- **Contract-First (single-writer):** keep `messages[0]` **100% byte-identical** across children (never put timestamps, worker IDs, schema hints, dependency outputs, or CSV/glob file contents in `messages[0]`). Assign disjoint output functions/files and integrate via the single orchestrator.

## Model-aware reasoning (Qwen4 vs Muse Glimmer)

`scripts/l0xre-fanout.py` inspects `/props` (`chat_template_caps` + `chat_template`) automatically so prime, children, synthesis, and judges share the exact same `messages[0]`:

- **Qwen4 (`enable_thinking` + `low|high|xhigh`, rejects `medium`):** supports `--no-thinking` and `--reasoning-budget 512..1024` (e.g. `768`). Unsupported `--reasoning-effort medium` downgrades cleanly to `low` with a note.
- **Muse Glimmer (`low|medium|high|xhigh`, no `enable_thinking`, ignores `reasoning_budget_tokens`):** its template defaults to **`xhigh` (strength 512)** if omitted, and sending `"none"`/`"off"` snaps back to `xhigh`. `scripts/l0xre-fanout.py` automatically defaults Glimmer fan-out bursts to **`--reasoning-effort low` (strength 8)**, maps `--no-thinking` / `none` / `off` / `--reasoning-budget <= 1024` to `low`, `1025..2048` to `medium`, and `> 2048` to `high`. Pass `--reasoning-effort medium` explicitly for harder multi-constraint tasks.

## Reasoning & token budgeting

Reasoning models can spend **50–90%** of a child's budget inside `<think>`, truncating code at low caps.

- Defaults: `--max-tokens 8192`, `--auto-continue 1` (warm-KV resume + duplicate fence strip + `<think>`-only retry with minimal reasoning), `--max-repairs 1`, `--stall-timeout 60`. `temperature` is omitted by default so workers inherit the server's tuned `/props` default (`1.0` on Qwen4 and Muse Glimmer) unless you pass `--temperature` or per-task `"temperature"`.
- Empty content (`content == ""`) skips `validate_cmd` (`rc=-2`) and retries fresh without feeding an empty assistant message into repair.
- `scripts/l0xre-fanout.py` auto-strips outer markdown code fences when `--extract-code`, a code `--ext`, or a non-markdown `--validate-cmd` is set, and rejects remaining raw outer ```` ``` ```` fences (`rc=-3`) before running validation (preventing JS `node --check` from falsely accepting fenced modules as tagged template literals).
- **Mechanical transforms / summaries / JSON extraction:** `--no-thinking` (auto-maps to `low` on Glimmer).
- **Focused audits / small edits:** `--reasoning-budget 512..1024` on Qwen4 (auto-maps to `low` on Glimmer).
- **Whole-file code or `best-of` builds:** `--reasoning-budget 2048` on Qwen4 (`--reasoning-effort medium` or `high` on Glimmer) with `--max-tokens 16384`.
- **Per-task overrides** in `--tasks-file` / `--stdin-json`: `{ "name", "prompt", "max_tokens", "reasoning_budget", "reasoning_effort", "no_thinking", "temperature", "ext", "validate_cmd", "schema", "depends_on" }`.

## Execution

Run the bundled cross-platform Python helper relative to this skill directory (Python 3 stdlib only, no dependencies):

- **Linux / macOS / WSL:** `python3 scripts/l0xre-fanout.py <command> ...`
- **Windows (PowerShell / cmd):** `python scripts\l0xre-fanout.py <command> ...`

## Core recipes

1. **Readiness check:**
   ```bash
   python3 scripts/l0xre-fanout.py status
   ```
   *(Windows: `python scripts\l0xre-fanout.py status`)*
2. **Oracle-verified code burst (with warm-KV self-repair):**
   ```bash
   python3 scripts/l0xre-fanout.py run \
     --url "${L0XRE_URL:-http://127.0.0.1:8080}" \
     --system-file shared_brief.md --context-file path/to/shared.js \
     --tasks-file tasks.json \
     --max-tokens 8192 --reasoning-budget 768 --auto-continue 1 \
     --validate-cmd 'node --check {file}' --max-repairs 1 \
     --out-dir ./fanout_out --extract-code --summary-only
   ```
   (`{file}` and `{name}` are safely quoted for POSIX and Windows shells; use `python3 -m py_compile {file}` for Python.)
3. **Structured JSON extraction (`--schema-file`, optional `--strict-json`):**
   ```bash
   python3 scripts/l0xre-fanout.py run \
     --context-file doc.md --tasks-file extract_tasks.json \
     --schema-file schema.json --strict-json --no-thinking \
     --out-dir ./extract_out --summary-only
   ```
   Raw `content` is always preserved alongside `schema_valid`, `schema_errors`, and `parsed` in `manifest.json`.
4. **DAG wave pipeline (`depends_on`):**
   Give task objects `"depends_on": ["spec"]`. Cycles and missing deps fail before dispatch; topological waves run concurrently and prepend `=== DEPENDENCY OUTPUT: <dep> ===` (capped at `--dep-max-chars 12000`) to dependent user turns.
5. **Best-of-N with oracle filter + disagreement-aware judge:**
   ```bash
   python3 scripts/l0xre-fanout.py best-of \
     --system-file shared_brief.md --context-file path/to/shared.js \
     --prompt-file hard_task.md --n 4 --temps 0.3,0.6,0.9 \
     --reasoning-budget 768 --validate-cmd 'node --check {file}' \
     --out-dir ./bo_out --extract-code --summary-only
   ```
   Writes `winner.<ext>`, candidate files, and `manifest.json` (`winner`, `passing_names`, `judge.disagreements`). Pass `--angles "..."` (repeatable) for diverse approaches or `--no-judge` to pick the first passing candidate.
6. **Batch map-reduce (`--from-csv` or `--glob`):**
   ```bash
   python3 scripts/l0xre-fanout.py run \
     --from-csv items.csv --name-col id --include-file-col path \
     --template 'Review {id} ({category}): return JSON {ok: true}.' \
     --no-thinking --out-dir ./csv_out --summary-only
   python3 scripts/l0xre-fanout.py run \
     --glob 'src/**/*.py' --inline-glob-file \
     --template 'Audit {filename} for edge cases.' \
     --no-thinking --out-dir ./glob_out --summary-only
   ```
   Placeholder substitution uses regex `{identifier}` matching only, so literal JSON/JS `{}` braces never error.
7. **Incremental resume & stall safety:**
   Re-run any interrupted or partially failed burst with **`--resume --out-dir <same_dir>`** to skip healthy tasks (no error, not truncated, validation/schema passed) and rerun only failed/clipped/stalled entries.

## Verification, Server URL & HTTP Fallback

- Check the summary table for `finish` (`length!`, `stall_timeout`, `ERROR`), `val` (`ok`/`FAIL`/`-`), and `c/r` (`continues/repairs`). Read outputs from `--out-dir` or `manifest.json` and include a one-line telemetry summary (`children`, `wall_s`, `agg_gen_tps`, `prefix_cache_hit_pct`, `truncated_count`, `invalid_count`).
- URL defaults to `$L0XRE_URL` or `http://127.0.0.1:8080` (trailing `/v1` is stripped automatically; optional `--api-key` / `$L0XRE_API_KEY`).
- HTTP fallback if `scripts/l0xre-fanout.py` is unavailable: `curl -sf "${L0XRE_URL:-http://127.0.0.1:8080}/props"` and `curl -sf "${L0XRE_URL:-http://127.0.0.1:8080}/slots"` (Windows PowerShell: `$u = if ($env:L0XRE_URL) { $env:L0XRE_URL } else { 'http://127.0.0.1:8080' }; Invoke-RestMethod "$u/props"; Invoke-RestMethod "$u/slots"`).
- Normal single-user requests share the exact same server with zero restart (`L0XRE_TREE_SOLO_ONLY=1`). If `status` reports `SINGLE-SLOT (-np 1)`, restart with default multi-slot mode on 24 GB+ GPUs (`./start.sh` / `.\start.cmd`, or `--serve 9`) or `--fanout 4` on 12 GB GPUs (for example `./start-glimmer-low.sh --fanout 4` or `.\start-glimmer-low.cmd --fanout 4`).
