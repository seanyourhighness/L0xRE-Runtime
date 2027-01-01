# L0xRE-NEXT v0.3.6 release notes

[Download](https://github.com/seanyourhighness/L0xRE-Runtime/releases/tag/l0xre-v0.3.6) · [v0.3.5 release notes](V035-RELEASE.md) · [Installer](../install/README.md) · [Legacy quants](LEGACY-QUANTS.md) · [`/uncensored` skill](../skills/uncensored/SKILL.md) · [`/fanout` v2 skill](../skills/fanout/SKILL.md)

**4-family long-context prefill hotfix (`source_commit: 8cb1a33c`, repackaged over the verified `v0.3.5` CUDA 13.3 runtime binaries, `205` cubins / `0` PTX): eliminates silent `stage_pool` fallback cliffs on Glimmer (`3.01×` on `glimmer-low` 12 GB, `7.64×` on `glimmer-mid --low-vram`), removes the Qwen4 `~111K` unsplit staging cliff (`2.8×–9.9×`) and enables `L0XRE_QSA_SCORE_TC=1` (`+9%–25%` long-context prefill), matches Qwen3.8 staging buffers (`6.55×` at `32K`), and turns on staged checkpoints for Inkling (`2.9×–3.7×`).**

> **Release scope:** This is a fast **configuration-only hotfix** updating `launch.py` and `profiles/*.json` across all 6 Linux and Windows archives while reusing the verified `v0.3.5` CUDA 13.3 binaries (`205` cubins / `0` PTX). A follow-up binary release (`v0.3.7`) will ship grouped QSA prefill kernels to flatten Qwen4 `512K–1M` prefill further.

### 1. What was fixed (all 16 affected profiles; `glimmer-high` unchanged)

- **Muse Glimmer 1.5 (`glimmer-low`, `glimmer-mid`):** Raised `L0XRE_KV_STAGE_BLOCKS` from `256`/`512` to **`4096`** (`64 MiB`) across base, `low_vram`, `fanout`, and `serve` tiers to stop silent fallback off staged FlashAttention past `~16K–64K` tokens. Enabled `L0XRE_GLIMMER_QSA_HOST_INDEX="1"` on `glimmer-mid` below `17,000 MiB` free (previously `INDEX_FRONT` was ignored without `HOST_INDEX="1"`, saving `204 MiB`). Kept `glimmer-low`'s `--low-vram on` mode fast at `-b 512 -ub 512` using non-ubatch trims (`DFLASH_MAX_UBATCH=64`, `INT8_CHUNK_MB=8`, `PAIR1_CHUNK_MB=8`, `INDEX_FRONT=0`, `SCRATCH_ROWS=64`).
- **Qwen4 V4 (all 10 `qwen4-*.json` profiles):** Set explicit `L0XRE_KV_STAGE_BLOCKS` and `L0XRE_KV_STAGE_SPLIT` (`4096/4096` on `8gb`/`reduced-12gb`/`mid-12gb` and `1m`/`512k` `--low-vram`, `6144/6144` base on `1m`/`512k`/`mid`/`high`/`high-16gb`, `12288/12288` at `>=22,500–23,500 MiB` free) and enabled `L0XRE_QSA_SCORE_TC="1"` in base `env`.
- **Qwen3.8 (`qwen38-low`, `qwen38-mid`):** Raised `qwen38-low` base `L0XRE_KV_STAGE_BLOCKS` `256 → 1536` (matched with `STAGE_SPLIT=1536`, restoring `6144/6144` at `>=14,500 MiB` free); added `20,500 MiB` `memory_env` tier (`HOT=2048`, `6144/6144`) on `qwen38-mid`.
- **Inkling 2 Mini (`inkling-1m`, `inkling-512k`):** Enabled `L0XRE_SERVER_CKPT_STAGE="1"`, `L0XRE_SERVER_CKPT_HUGE="0"`, and `--ctx-checkpoints 4` to stop synchronous checkpoint-save stalls during long-context prefill.

### 2. Measured before / after prefill (real non-repeating 2.9 MB code/docs corpus)

| Profile (GPU / Mode) | `v0.3.5` (t/s) | `v0.3.6` config (t/s) | Gain | Peak VRAM (MiB) | Overflows |
| --- | ---: | ---: | ---: | ---: | ---: |
| `glimmer-low` (RTX 3060 12 GB, `1u`) | `131K: 243.8` | `131K: 734.1` / `508K: 656.6` | **`3.01×`** | `10,887` | `0` |
| `glimmer-low` (RTX 3060 12 GB, `--low-vram on`, `-ub 512`) | `131K: 243.8` | `131K: 708.3` / `262K: 691.4` | **`2.91×`** | `10,859` | `0` |
| `glimmer-mid` (RTX 4090, `--low-vram on`) | `262K: 292.9` | `262K: 2,237.6` | **`7.64×`** | `15,352` | `0` |
| `glimmer-mid` (RTX 4090, `16 GB` cap, `HOST_INDEX=1`) | `262K: 2,880.7` (`15,476 MiB`) | `262K: 2,783.2` (`15,272 MiB`) | **`-204 MiB`** | `15,272` | `0` |
| `qwen4-mid-1m` (RTX 4090, `--serve 16`, `SS=12288`) | `524K: 1,440.9` | `524K: 4,025.7` | **`2.79×`** | `17,336` | `0` |
| `qwen4-mid-1m` (RTX 4090, `1u`, `SS=6144, TC=1`) | `196K: 611.7` / `262K: 723.7` | `196K: 4,525.1` / `262K: 4,791.8` | **`7.40×` / `6.62×`** | `15,346` | `0` |
| `qwen4-1m` (RTX 3060 12 GB, `--low-vram on`, `SS=4096, TC=1`) | `131K: 1,117.1` / `262K: 942.2` (`TC=0`) | `131K: 1,396.7` / `262K: 1,177.6` | **`+25.0%`** | `11,065` | `0` |
| `qwen4-mid-12gb` (RTX 3060 12 GB, `--serve 5`, `SS=4096`) | `131K: 1,128.7` / `262K: 903.4` (`1u, SS=0`) | `131K: 1,235.0` / `262K: 1,083.6` (`--serve 5`) | **`+19.9%`** | `11,069` | `0` |
| `qwen4-8gb` (RTX 3060 12 GB, `--serve 5`, `SS=4096`) | `131K: 327.5` / `262K: 630.3` (`SS=2048`) | `131K: 1,230.4` / `262K: 1,067.9` | **`3.76×` / `1.69×`** | `6,845` | `0` |
| `qwen38-low` (RTX 3060 12 GB, `1u`) | `32K: 119.2` | `32K: 781.3` / `244K: 532.5` | **`6.55×`** | `11,375` | `0` |
| `qwen38-low` (RTX 3060 12 GB, `--low-vram on`) | `32K: 119.2` | `32K: 691.8` / `244K: 499.3` | **`5.80×`** | `10,909` | `0` |
| `inkling-1m` (RTX 4090, `1u`, `CKPT_STAGE=1`) | `131K: 695.8` / `262K: 787.8` | `131K: 2,582.3` / `262K: 2,265.0` | **`3.71×` / `2.88×`** | `11,032` | `0` |

### 3. Windows 12 GB / 16 GB desktop headroom notes

- **`glimmer-low` `--low-vram on`** preserves `-b 512 -ub 512` (`10,859 MiB` peak at `262K` on Linux, `691.4 t/s`). Switching to `-ub 256` saves `98 MiB` (`10,761 MiB`) at a **`-29%` prefill penalty** (`508.0 t/s`), so it is left opt-in: if Windows DWM/desktop apps push a 12 GB card into WDDM paging, append **`-- -b 512 -ub 256`** to `start-glimmer-low.cmd`.
- **`glimmer-mid` on 16 GB cards** now enables `L0XRE_GLIMMER_QSA_HOST_INDEX="1"` below `17,000 MiB` free (`15,272 MiB` peak at `262K`, `-204 MiB` vs `v0.3.5`).
- **`qwen4-mid-12gb --serve 5`** measured `11,069 MiB` peak (`119 MiB` above the `10,950 MiB` floor; still `1,219 MiB` under `12,288 MiB`). On crowded Windows desktops, pass `--single-user` or `--moe-cache-mib 2304`.
- **Bypassing the launcher:** When running `bin/llama-server` directly on `v0.3.5`, set `L0XRE_KV_STAGE_BLOCKS=4096` (Glimmer) or `L0XRE_KV_STAGE_BLOCKS=4096` + `L0XRE_KV_STAGE_SPLIT=4096` (Qwen4 12 GB) before launch; `launch.py` in `v0.3.6` applies all of these automatically.

### Verification scope

- **Config & governance checks:** `check.sh` PASS (`3,789 / 3,789` hook lines across `82` upstream files, `0` new upstream lines); `test_launcher.py` + `test_governance.py` (`31/31` OK); `audit_profiles.py --check-launch` (`17` profiles, `0` errors).
- **Live GPU-verified (Linux `sm86` RTX 3060 & Linux `sm89` RTX 4090):** All before/after depth sweeps above ran against a real non-repeating code/docs corpus (`0` overflows). Qwen4 greedy parity verified: `split6144` & `split12288` vs `split0` = **`64/64` exact** at `65K` and `131K`; `L0XRE_QSA_SCORE_TC=1` vs `0` = **`52/64` exact** then reconverging immediately at `65K`, and **`64/64` exact** at `131K`.
- **Repackaged / archive-verified scope:** Linux `sm120` and Windows `sm86`/`sm89`/`sm120` reuse the verified `v0.3.5` CUDA 13.3 runtime binaries (`205` cubins / `0` PTX) with updated `launch.py` and `profiles/*.json`; verified by `verify_archives.py` (checksums, manifest, internal file structure) and GitHub Actions `linux` + `windows` checks.

### SHA-256 checksums

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `L0xRE-v0.3.6-linux-sm86.tar.zst` | 431,613,851 | `994cd785447a994064dcda050f48179b4958c2767fe84cf0e301aa92fd2d7e84` |
| `L0xRE-v0.3.6-linux-sm89.tar.zst` | 431,622,865 | `60a6ddb239452daa898fdfa0f6653a3503fbd2c2fe515115379570583965b1c0` |
| `L0xRE-v0.3.6-linux-sm120.tar.zst` | 435,906,998 | `2402ab3094dfeecdef7eb4af15c9fb9b505e5fe0c5a6616c2edde005af4a6b31` |
| `L0xRE-v0.3.6-windows-sm86.zip` | 433,380,399 | `d04f98b8453f7638a40fd17a4a00b4ffa135df0016b129c576e0e0d194799eb7` |
| `L0xRE-v0.3.6-windows-sm89.zip` | 434,541,839 | `f494d74f1808f5cc592e2c72e44e3c43aac69ae4e02c8d82615e2bbb451fd4d0` |
| `L0xRE-v0.3.6-windows-sm120.zip` | 437,768,779 | `839344ec967452e26810b31888a7225e8a199ec29a121a6c1d7d798330434acb` |
| `release-manifest-v0.3.6.json` | 26,730 | `eb2630f4ef6da850b2fce0e8c5617a85c0d8eadd0a2d4121a368708b779a19f3` |

Repackaged from `8cb1a33c80c0678404687ac83e576848a581349b` over the verified `v0.3.5` CUDA 13.3 runtime binaries (`l0xre-kv` `9c7591c31bf0cb9683385aab52b65bc8e0f3a0da`).
