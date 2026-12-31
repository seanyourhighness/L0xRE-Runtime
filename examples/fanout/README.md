# `/fanout` Examples — What Works Well

Shared-prefix fan-out (`skills/fanout/scripts/l0xre-fanout.py`) shines when **N independent readers or competing candidates share one large KV prefix** (`messages[0]`), and loses when you slice one tightly coupled creative artifact into blind pieces.

## When `/fanout` wins vs. single-stream

| Pattern | Fit | Why |
| --- | --- | --- |
| **Multi-lens code / scene critique + synthesis** | **Strong win** | 4 specialist reviewers share one full file/HTML prefix (~98–99% cache hit), find orthogonal bugs in parallel, and a single writer applies the merged fixes. |
| **Strict-JSON structured extraction** | **Strong win** | `--no-thinking --strict-json --schema-file` extracts independent rows/sections from one shared doc in seconds with guaranteed schema conformance. |
| **`best-of` oracle-verified code or complete-build tournament** | **Strong win** | Diverse `--angles` generate complete self-contained candidates; executable `--validate-cmd` filters broken ones, and the judge surfaces behavioral disagreements. |
| **Decoupled 2-wave DAG (`spec -> tests + docs`)** | **Good fit** | Wave 1 freezes the interface once; Wave 2 generates truly disjoint artifacts in parallel without cross-module coupling. |
| Blind spatial slicing of one 3D scene / shader / UI | **Anti-pattern** | Workers cannot see sibling coordinates, bloom, or camera framing — seam/winding bugs and serial integration debugging outweigh parallel decode speed. |
| Short single-file edits / iterative render-inspect loops | **Anti-pattern** | Single-stream keeps full context coherently and finishes faster with fewer defects. |

> **Tip:** Run commands from the repo root. Pass `--url <base_url>` or set `L0XRE_URL` if your server is not on `http://127.0.0.1:8080`. On Windows PowerShell, replace `python3` with `python` and `\` line continuations with `` ` ``. `l0xre-fanout.py` omits `temperature` by default so workers inherit the server's tuned `/props` default.

## 1. Parallel multi-lens code or 3D-scene audit + synthesis

Use one full source file (or a single-stream Three.js HTML build) as the shared prefix and fan out 4 specialist lenses:

```bash
python3 skills/fanout/scripts/l0xre-fanout.py run \
  --system "You are a senior engineer auditing one Python script. Cite exact function names and code. No fluff." \
  --context-file doctor.py \
  --tasks-file examples/fanout/audit-tasks.json \
  --reasoning-budget 768 --max-tokens 4096 \
  --synthesize "Merge the 4 audit outputs into a single concise prioritized checklist (top 8 items, deduplicated, P0/P1/P2)." \
  --synth-max-tokens 2048 \
  --out-dir ./fanout_audit --summary-only
```

For a **Build-then-Parallel-Critique** workflow on 3D/UI scenes (works well on 12 GB GPUs too): build a cohesive v1 in single-stream first, then pass `--context-file scene.html` with 4 review prompts (`geometry`, `lighting`, `ux_camera`, `runtime_perf`) and `--reasoning-effort low` on Glimmer before applying fixes in a single pass.

## 2. Strict-JSON structured extraction (`--schema-file --strict-json`)

Extract independent structured records from one shared document with thinking disabled:

```bash
python3 skills/fanout/scripts/l0xre-fanout.py run \
  --system "Extract exact facts from the provided README only. Do not invent values." \
  --context-file README.md \
  --tasks-file examples/fanout/extract-tasks.json \
  --schema-file examples/fanout/extract-schema.json \
  --strict-json --no-thinking --max-tokens 1024 \
  --out-dir ./fanout_extract --summary-only
```

## 3. `best-of` oracle-verified code (or complete-HTML tournament)

Generate 4 complete, independent implementations using distinct `--angles`, filter them with an executable test command, and let the disagreement-aware judge choose the winner:

```bash
python3 skills/fanout/scripts/l0xre-fanout.py best-of \
  --system "Write clean, minimal, stdlib-only Python 3. Return ONLY the module source." \
  --prompt-file task.md --n 4 --ext .py \
  --angles "Minimal single-pass line buffer" \
  --angles "State-machine parser with explicit flush helper" \
  --angles "Generator-based line reader" \
  --angles "Defensive streaming parser normalizing CRLF/CR/LF" \
  --reasoning-budget 1024 --max-tokens 4096 \
  --validate-cmd 'python3 test_task.py {file}' \
  --extract-code --out-dir ./fanout_bestof --summary-only
```

For 3D/HTML scenes, swap `--ext .html` and ask each candidate for one **complete self-contained HTML file**, then render and compare screenshots side by side before polishing the winner.

## 4. Two-wave DAG (`depends_on`)

Freeze an interface contract in Wave 1 and fan out disjoint downstream outputs in Wave 2:

```bash
python3 skills/fanout/scripts/l0xre-fanout.py run \
  --context-file path/to/module.py \
  --tasks-file examples/fanout/dag-tasks.json \
  --reasoning-budget 1024 --max-tokens 4096 \
  --out-dir ./fanout_dag --summary-only
```

*(Example template — not included in the live benchmark table below.)*

## Verified live measurements (2026-12-31, `v0.3.4` runtime)

| Example | GPU / Profile | Workers | Wall time | Agg t/s | Prefix cache hit | Result |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| 1. Multi-lens audit + synthesis (`doctor.py`) | RTX 4090 / `qwen4-mid-1m` (`--serve 16`) | 4 | `20.49s` | `436.6` | `98.5%` (`10,602/163`) | 4/4 `stop`, 0 truncated; surfaced real `OSError`, `Path("nvidia-smi")`, `ldd`, manifest subkey & `/proc` bugs |
| 2. Strict-JSON extraction (`README.md`) | RTX 4090 / `qwen4-mid-1m` (`--serve 16`) | 4 | `3.62s` | `323.0` | `98.1%` (`32,229/634`) | 4/4 `stop`, 4/4 schema-valid JSON, accurate values |
| 3. `best-of` oracle-verified SSE parser | RTX 4090 / `qwen4-mid-1m` (`--serve 16`) | 4 | `21.40s` | `525.0` | `71.9%` (`1,221/478`) | 2/4 passed unit-test oracle; judge flagged 5 behavioral diffs, picked `cand-2` |
| 1b. Build-then-Parallel-Critique (`38 KB` Three.js HTML) | RTX 3060 12 GB / `glimmer-low` (`--fanout 4`) | 4 | `72.21s` (`31.06s` prime) | `93.2` | `99.5%` (`55,268/263`) | 4/4 `stop`, 0 truncated (`effort=low`); caught real geometry, fog/bloom, `autoRotate` & perf bugs |
