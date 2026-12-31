# L0xRE-NEXT v0.3.5 release notes

[Download](https://github.com/seanyourhighness/L0xRE-Runtime/releases/tag/l0xre-v0.3.5) · [v0.3.4 release notes](V034-RELEASE.md) · [Installer](../install/README.md) · [Legacy quants](LEGACY-QUANTS.md) · [`/uncensored` skill](../skills/uncensored/SKILL.md) · [`/fanout` v2 skill](../skills/fanout/SKILL.md)

**Upstream `llama.cpp` sync (`08bf0f46`, +166 commits) with a tightened fork footprint (`4,481 → 3,789` hook lines across `82` upstream files), hill-climb speed promotions across RTX 4090 and RTX 3060 (`823.0 agg t/s` 8u on `qwen4-mid-1m`, `175.0 agg t/s` 4u on `glimmer-low`), ragged direct-bank hybrid MoE prefill bugfix (`6f6bbb0a`) restoring `d_lp_tok0 = 0.0` parity on `qwen4-8gb` and `qwen4-mid-12gb`, orthogonal-projection (`project`) refusal control vectors pinned for all 4 model families with zero-overhead `--cvec-start-off` standby and updated [`/uncensored`](../skills/uncensored/SKILL.md), and launcher QOL flags.**

### 1. Upstream `llama.cpp` sync & fork footprint reduction (`08bf0f46`, `7cc33335`)

- **Upstream sync:** Merged `166` upstream `llama.cpp` commits (`4d2408eae12d → 08bf0f46550c84abdc97bd94e34c944899a69e69`), resolving 9 conflicted files plus semantic guards for BF16 Q-cast in QSA attention, ragged/non-dim2 ESCHA skip of the upstream 3D disk-backed host tier, reserve-graph anchor stripping, and CUDA graph update ordering.
- **Tightened hook footprint:** Reduced upstream diff lines from **`4,481` → `3,789`** (`-692` lines across `82` upstream files) by moving host-KV graph dispatch and clean-up paths into owned helpers while preserving all L0xRE kernels, launchers, and embedded WebUI updates.

### 2. Hill-climb speed promotions & ragged direct-bank MoE prefill fix (`6f6bbb0a`)

- **Speed promotions:** Promoted compact QSA slot tables (`L0XRE_QSA_POOL=4`) and widened grouped MoE prefill thresholds (`L0XRE_ESCHA_PAIR1_MOE_I8_MIN=96`), plus OOM-safe lazy growth in tight-VRAM hybrid profiles:
  - **`qwen4-mid-1m` (RTX 4090 `sm89`, `--serve 16`):** `1u 305.0 → 310.4 t/s` (**`+1.8%`**), `4u 398.5 → 437.7 agg t/s` (**`+9.8%`**), `8u 676.6 → 823.0 agg t/s` (**`+21.6%`**), peak `17,406 MiB` (`16,676 MiB` idle).
  - **`glimmer-low` (RTX 3060 `sm86`, `--fanout 4`):** `1u 105.3 → 111.4 t/s` (**`+5.8%`**), `4u 166.5 → 175.0 agg t/s` (**`+5.1%`**), peak `11,109 MiB` (`10,915 MiB` idle).
- **Ragged direct-bank MoE prefill bugfix (`6f6bbb0a`):** Fixed a pre-existing bug in `ggml/src/ggml-cuda/escha-pair1.cu` where `escha_pair1_moe_grouped_m8_kernel` and `escha_pair1_moe_grouped_m8_splitk_kernel` (`9 <= n_tokens <= 96` under `L0XRE_ESCHA_PAIR1_MOE_I8_MIN=96`) ignored `(bank_code, slot_map_dev, bank_n_slots)` during direct-bank prefill and read uninitialized/stale expert slots instead of the device cache bank. Restores exact `d_lp_tok0 = 0.0` logprob parity vs all-GPU baselines on both `qwen4-8gb` and `qwen4-mid-12gb`, covered by 5 new poisoned-buffer (`0xA5A5`) `[PAIR1 ragged direct-bank]` GPU regression tests.

### 3. Pinned 4-family refusal control vectors (`project` mode) & launcher QOL

- **All 4 model families pinned in `assets.json` & `MODEL-SHA256SUMS`:**
  - `qwen4-*` (all 10 profiles): `Qwen4-35B-A3B-experimental-speed-projection.gguf` (`321,376` B, `c457b10f1e9996c04fde29cdb7aef5f7d63ab0920785f89b6958f5bb8c0704de`)
  - `glimmer-*` (`glimmer-low`, `glimmer-mid`, `glimmer-high`): `Muse-Glimmer-1.5-30B-refusal-direction.gguf` (`1,360,256` B, `9665431790c4797100c66a4c48a0e548ee8cb06e43db078e3841bfbdd9d165fe`)
  - `qwen38-*` (`qwen38-low`, `qwen38-mid`): `Qwen3.8-27B-S-mirai-refusal-direction.gguf` (`1,293,184` B, `3f3432d09822864e0bcb4aff27f52ef58424fa92734e352a6abe67c2b570d879`)
  - `inkling-*` (`inkling-1m`, `inkling-512k`): `refusal-inkling2-late.gguf` (`222,432` B, `025f862925385fefeefc9cf6e1dbc48d04f5405bfa9d10f98ca6d7c4c47fd1cb`)
- **Zero-change default standby:** Profiles ship with `--cvec-start-off` standby and live `/l0xre/cvec` switching (`project` / `add` mode and live `--scale`). Updated [`skills/uncensored/`](../skills/uncensored/SKILL.md) supports `on`, `off`, `toggle`, `status`, and `scale --scale FLOAT`.
- **Launcher QOL flags:** Added `--uncensored`, `--cvec-start-off`, `--control-vector`, `--cvec-mode {add,project}`, `--cvec-scale`, `--cvec-layers`, `--ui` / `--no-ui`, `--metrics`, `--thinking`, `--thinking-budget`, and `--context`.

### 4. `/fanout` skill hardening & verified examples

- **Auto-fence stripping & JS fence guard (`skills/fanout/scripts/l0xre-fanout.py`):** Automatically strips outer markdown code fences for code extensions / non-markdown `--validate-cmd`, and rejects remaining raw outer ```` ``` ```` fences (`rc=-3`) before running `node --check` (which otherwise accepts fenced JS as tagged template literals).
- **Server-default sampling:** `--temperature` now defaults to unset (`None`), omitting `"temperature"` from payloads unless overridden so workers inherit each server's tuned `/props` temperature (`1.0` on Qwen4 and Muse Glimmer).
- **Guidance & runnable fixtures ([`examples/fanout/`](../examples/fanout/README.md)):** Steers 3D/visual/UI builds to `best-of` complete-scene tournaments or Build-then-Parallel-Critique instead of blind spatial slicing, fixes the HTTP fallback to honor `L0XRE_URL`, and ships runnable fixtures with live measurements on RTX 4090 (`qwen4-mid-1m`) and RTX 3060 (`glimmer-low`).

### Verification scope

- **G0 (governance & configs):** `check.sh` PASS (`3,789 / 3,789` hook lines across `82` upstream files); `audit_profiles.py --check-launch` PASS (`17` profiles, `0` errors).
- **G1 (archives, cubins, PTXAS, standalone boot):** All 6 archives built from `2159902f6bb4f169e715cad0cc45fbb6aea334bb` (`l0xre-kv` `9c7591c31bf0cb9683385aab52b65bc8e0f3a0da`, CUDA 13.3, embedded WebUI, `17` profiles), each verified with **`205` target cubins and `0` PTX blobs** (`sm_86`, `sm_89`, `sm_120a`). Post-fix `escha-pair1.cu` PTXAS verified `80/80` kernels with `0` bytes stack/spill on `sm_86`, `sm_89`, and `sm_120a`. `verify_archives.py --extract-check` reported `0` errors (`--version OK` on Linux `sm86`/`sm89`/`sm120`); extracted Windows `llama-server.exe --version` passed with bundled DLLs only on all 3 (`sm86`/`sm89`/`sm120`).
- **G2 (unit tests & isolation):** `87/87` runnable tests PASS (`2` expected standalone skips: `test-l0xre-leak`, `test-l0xre-device-logits`), `test-fusion` PASS (`llama` + `qwen35moe`), `test-llama-archs` PASS (`462/462`), all 5 new `[PAIR1 ragged direct-bank]` tests PASS under both default and `MOE_I8=1 / MOE_I8_MIN=96 / M8_SPLITK=4`, and `leak.py --share` (`qwen4-mid-1m`, `8` slots, `31,330` tokens) passed bit-identically (`max difference 0`, `0/39,936` draft score diffs).
- **G3 / G4 (live parity, speeds, VRAM & cvec):**

| Profile (Arch / GPU) | Parity vs Baseline | `1u` t/s | `4u` agg t/s | `8u` agg t/s | Peak VRAM (MiB) | Notes |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `qwen4-mid-1m` (`sm89` RTX 4090, `--serve 16`) | `3/3` exact vs pre-merge | `310.4` (`+1.8%`) | `437.7` (`+9.8%`) | `823.0` (`+21.6%`) | `17,406` (`16,676` idle) | `/metrics` 200, cvec `project` `off1==off2`, `on1` changed |
| `qwen4-8gb` (`sm89` RTX 4090, `--serve 5`) | `d_lp_tok0 = 0.0 × 4` vs all-GPU `qwen4-1m` (`41/42/35/673` tok) | `189.0` | `246.7` | — | `7,636` (`7,110` idle) | 4-slab ragged, `DIRECT_PREFILL=1` active |
| `qwen4-mid-12gb` (`sm89` RTX 4090, `--serve 5`) | `32/32 × 4` (`d_lp_tok0 = 0.0`) vs `qwen4-mid-1m` | `232.3` | `353.9` | — | `11,996` (`11,292` idle) | 4-slab ragged, `DIRECT_PREFILL=1` active |
| `qwen38-low` (`sm89` RTX 4090, `-np 1`) | smoke coherent | `67.1` | — | — | `10,158` | cvec `project` `off1==off2`, `on1` changed |
| `glimmer-low` (`sm86` RTX 3060, `--fanout 4`) | `d_lp_tok0 = 0.0 × 3` vs pre-merge | `111.4` (`+5.8%`) | `175.0` (`+5.1%`) | — | `11,109` (`10,915` idle) | `/metrics` 200, cvec `project` `on1` changed |

- **G5 (live GPU vs build-only scope):** Linux `sm86` (RTX 3060) and Linux `sm89` (RTX 4090) were tested live with full parity/cvec/metrics checks. Linux `sm120` and Windows `sm86`/`sm89`/`sm120` are build-, cubin-, PTXAS-, checksum-, and isolated `--version`-verified. Inkling weights were not present on the test bench (`test-l0xre-inkling*` passed in G2).

### SHA-256 checksums

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `L0xRE-v0.3.5-linux-sm86.tar.zst` | 436,425,392 | `6726bbbef7ea187c572c37fe5e9444cbfc261191a7ff346381778377f4bc87db` |
| `L0xRE-v0.3.5-linux-sm89.tar.zst` | 436,694,679 | `5ba56fa8e5d045bd97ee1892c4065a1aea71a92c456a1cb9474f8fc95fbe937b` |
| `L0xRE-v0.3.5-linux-sm120.tar.zst` | 440,797,740 | `567dbeac6d7018c0a70df28e4ce04b72f69339f4d410f2110cdcf4e3dfe221cb` |
| `L0xRE-v0.3.5-windows-sm86.zip` | 433,379,931 | `7c6fb043836dcd8c8a0b0bf361c10962ed53215ff512a80d2e705ef82532b308` |
| `L0xRE-v0.3.5-windows-sm89.zip` | 434,541,366 | `0e2a6be7631f4be1f75654bf2620ef0617418ab9cc174548f812503188abecfa` |
| `L0xRE-v0.3.5-windows-sm120.zip` | 437,768,312 | `56a2e1475dca9827f6fe5b40b5fbd24c7d61fcdf8ebeaba578e4704f583f751a` |
| `release-manifest-v0.3.5.json` | 26,730 | `6b6bbf4420aef33c6b73e652d6131b3859fd18f0c2c258e850effec3a8fde1f1` |

Built from `2159902f6bb4f169e715cad0cc45fbb6aea334bb` with the clean-room `l0xre-kv` library at `9c7591c31bf0cb9683385aab52b65bc8e0f3a0da` and CUDA 13.3.
