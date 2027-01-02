# L0xRE-NEXT v0.3.7 release notes

[Download](https://github.com/seanyourhighness/L0xRE-Runtime/releases/tag/l0xre-v0.3.7) · [v0.3.6 release notes](V036-RELEASE.md) · [Installer](../install/README.md) · [Legacy quants](LEGACY-QUANTS.md) · [`/uncensored` skill](../skills/uncensored/SKILL.md) · [`/fanout` v2 skill](../skills/fanout/SKILL.md)

**5-family binary release (`source_commit: beaf0db6`, CUDA 13.3, `205` cubins across all 6 Linux & Windows archives): adds **Tencent Hy4.1-Flash 220B-A12B (`hy41-flash`)** with `Q8_0` Engram async mailbox, 512K `q4_0` GPU kpool cache, DFly2 `Q5_K_M` drafting, on-demand `Q8_0` vision, and cross-platform VRAM/RAM auto-fit; ships grouped QSA prefill (`G=8`) and promoted T460 speedups across Qwen4 V4 (all-GPU & hybrid) and Muse Glimmer 1.5 V3; flips `L0XRE_PREFILL_WARMUP` default off; and fixes a consecutive pure-greedy `sampler-reuse` crash.**

### 1. Highlights

- **New model family — Hy4.1-Flash 220B-A12B (`hy41-flash`, aliases `hy4`, `hy41`, `hy4.1`):**
  - Pinned backbone (`L0xRE-Hy4.1-flash-V4-2.5bpw.gguf`, `54.01 GB`) + DFly2 speculative draft (`dfly-Hy4.1-flash-Q5_K_M.gguf`, `600 MB`) on HuggingFace (`YourHighnessLA/L0xRE-Hy4.1-flash-V4-2.5bpw`, commit `a630436495ca2e07fe66cf951c4983cb2fd276f4`).
  - External pinned companions auto-downloaded by the launcher:
    - `Hy4.1-flash-engram-Q8_0.gguf` (`67.32 GB`, `Xylolabs/Hy4.1-flash-GGUF` commit `31292f9346c480b559804e8e5593b0574d8c154e`, `engram/Hy4.1-flash-engram-Q8_0.gguf_file`)
    - `mmproj-Hy4.1-flash-Q8_0.gguf` (`785 MB`, on-demand, `ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF` commit `3391f58804da748d8eb037a9c9be68d99726088e`)
  - **5090 / 64 GB reference + cross-platform auto-fit (`hy4_auto_fit`):** Probes GPU VRAM, host RAM, and OS (Linux, WSL2, Windows) to automatically choose `-c`, `-ctk`/`-ctv`, `-b`/`-ub`, `--moe-cache-mib`, and exact `-ot` GPU/CPU MoE layer split, including the measured `1,900 MiB` runtime overhead margin (`CUDA` context + `cuBLASLt` + `206 MiB` `hy4_kpool_cache`). Any flag passed after `--` overrides auto-fit verbatim. Windows uses mmap fallback for the 63 GB Engram table (no POSIX `RWF_NOWAIT`); NVMe SSD and `>= 64 GB` RAM are recommended.
  - **512K `q4_0` GPU kpool cache & lock-free Engram mailbox:** Sets `L0XRE_KV_HOST=0` so `hy_v4_flash` uses its native GPU `q4_0` MLA KV path (`1,944 MiB` at `524K`). Portable `_InterlockedExchange`/`_InterlockedOr` intrinsics compile cleanly on Windows MSVC.
- **Qwen4 V4 (all 10 profiles):**
  - Promoted `L0XRE_SERVER_RESULT_THREAD=1`, `L0XRE_SERVER_BATCH_GREEDY=1`, `L0XRE_TOPK1_ARGMAX=1`, `L0XRE_ESCHA_PAIR1_M8_SPLITK=2` across all 6 all-GPU and 4 hybrid profiles.
  - Promoted `L0XRE_MOE_HIT_FIRST=1` + `L0XRE_MOE_DIRECT_SKIP_USED=1` across all 4 hybrid profiles (`qwen4-8gb`, `qwen4-reduced-12gb`, `qwen4-mid-12gb`, `qwen4-high-16gb`).
  - Grouped QSA prefill (`L0XRE_QSA_PREFILL_GROUP=8`) and staged checkpoints (`CKPT_STAGE=1`, `CKPT_HUGE=0`) remain active across all 10 profiles.
- **Muse Glimmer 1.5 30B V3 (`glimmer-low`, `glimmer-mid`, `glimmer-high`):**
  - Promoted `L0XRE_SERVER_RESULT_THREAD=1`, `L0XRE_SERVER_BATCH_GREEDY=1`, `L0XRE_TOPK_FAST=1`, `L0XRE_TOPK1_ARGMAX=1`, `L0XRE_SERVER_CKPT_STAGE=1`, `L0XRE_SERVER_CKPT_HUGE=0`.
- **Reliability & VRAM fixes:**
  - **Fixed consecutive pure-greedy `sampler-reuse` crash:** `slot.reset()` now clears `smpl_reuse_key`, and `llama_context::set_sampler()` returns `true` immediately when the identical sampler is already attached — eliminating `GGML_ASSERT(chain->is_init == false)` crashes on consecutive `temp=0` requests without `--reasoning-budget`.
  - **Flipped `L0XRE_PREFILL_WARMUP` default to OFF:** Eliminates `+590 MiB` unexpected eager scratch allocation on profiles that did not opt in (`hy41-flash` opts in explicitly).

### 2. Measured `v0.3.7` A/B & 5-family full-context deep cliff results (RTX 5090, real non-repeating 8.59 MB source corpus)

| Profile / Run | Key Comparison vs `v0.3.6` | Deep Marginal Prefill (`pp_tps`) | Decode (`tg_tps`) | Peak VRAM (MiB) | Fatal / Overflows |
| --- | --- | --- | --- | ---: | ---: |
| `qwen4-mid-1m` (`1M`) | `507K`: `4,130 → 6,719` (`+63%`); `THINK`: `245.6 → 315.4` (`+28%`) | `64K: 6,562 · 256K: 7,184 · 512K: 6,616 · 768K: 6,271 · 1M: 6,189` | `1M: 186.8` · `CODE_WARM: 375.6` | `15,694` | `0` |
| `qwen4-high-16gb` (`512K`) | `64K/128K/253K`: `+23% / +39% / +25%`; `PROSE`: `+12%` | `128K: 5,220 · 256K: 5,030 · 500K: 4,798` | `500K: 153.2` · `CODE_WARM: 287.4` | `14,702` | `0` |
| `qwen4-mid-12gb` (`64K`) | Tight 12 GB headroom check | — | `CODE_WARM: 291.7 · THINK: 198.6` | `10,576` | `0` |
| `qwen4-8gb` (`64K`) | Tight 8 GB headroom check | — | `CODE_WARM: 264.4 · THINK: 207.9` | `6,704` | `0` |
| `glimmer-low` (`512K`) | `64K/128K/260K`: `+39% / +50% / +37%` | `8K: 2,078 · 64K: 2,410 · 256K: 2,527 · 500K: 2,008` | `500K: 202.7` · `CODE_WARM: 221.0` | `13,324` | `0` |
| `glimmer-mid` (`260K`) | `64K`: `+28%`; exact parity | `64K: 1,691 · 128K: 1,537 · 260K: 2,342` | `260K: 333.2` · `CODE_WARM: 181.1` | `17,394` | `0` |
| `inkling-1m` (`1M`) | `CODE_COLD`: `262.5 → 277.4`; `PROSE`: `165.9 → 175.2` | `128K: 3,212 · 512K: 2,397 · 1M: 2,066` | `1M: 262.7` · `CODE_COLD: 277.4` | `11,280` | `0` |
| `qwen38-low` (`258K`) | `122K` fill: `2,456 → 2,874` (`+17%`); `0/0` reallocs | `32K: 1,700 · 64K: 1,271 · 128K: 1,416 · 258K: 1,110` | `258K: 170.1` · `CODE_WARM: 195.5` | `12,446` | `0` |
| `hy41-flash` (5090, `512K`) | New family (`Q8_0` Engram + DFly `Q5_K_M`) | `32K: 2,061 · 64K: 1,990 · 128K: 1,928 · 256K: 1,532 · 458K: 1,340` | `458K: 63.3` · `CODE_WARM: 80.6` | `30,770` | `0` |
| `hy41-flash` (4090 auto-fit) | Predicted `21,912 MiB` vs measured `21,970 MiB` (`+58 MiB`) | — | `CODE_WARM: 62.5 · PROSE: 54.0` | `21,970` | `0` |

### 3. Hy4.1-Flash auto-fit tiers (defaults, override any flag after `--`)

| Free GPU VRAM | Default Context | `-b / -ub` | GPU / CPU MoE Layers | `--moe-cache-mib` | Est. Peak VRAM |
| --- | ---: | --- | --- | ---: | ---: |
| `>= 26,000 MiB` (32 GB / 5090) | `524,288` | `2048 / 2048` | `7 / 34` | `10,496` | `~28.4 GiB` |
| `19,000–25,999 MiB` (24 GB / 4090) | `262,144` | `2048 / 2048` | `5 / 36` | `7,168` (`6,912` Win) | `~21.9 GiB` |
| `13,000–18,999 MiB` (16 GB) | `131,072` | `1024 / 1024` | `1 / 40` | `4,096` | `~13.5 GiB` |
| `< 13,000 MiB` (12 GB) | `65,536` | `512 / 512` | `0 / 41` | `1,792` | `~9.6 GiB` |

Example override: `./start-hy41-flash.sh --context 131072 -- --moe-cache-mib 8192 -ctk q8_0 -ctv q8_0`.

### Verification scope

- **Source, PTXAS & governance:** `check.sh` PASS (`4,326 / 4,326` hook lines across `88` upstream files); `audit_profiles.py --check-launch` (`18` profiles, `0` errors); `test_launcher.py` (`21/21` OK); G1 PTXAS `0` spills on `escha-pair1.cu` (`81` kernels × 3 arches) and `l0xre-qwen4-argmax.cu` (`22` kernels × 3 arches); G2 GPU unit tests `88/88` built tests PASS.
- **Live GPU-verified (Linux `sm120` RTX 5090):** All 5 model families above verified to full context on real non-repeating code/docs corpus (`0` fatal logs, `0` overflows, exact greedy parity). Packed-kit G4b, G4 `leak.py --share`, and on-demand vision smoke run against the actual unpacked `L0xRE-v0.3.7-linux-sm120.tar.zst`.
- **Build- and archive-verified scope:** Linux `sm86`/`sm89` and Windows `sm86`/`sm89`/`sm120` built from exact commit `beaf0db6` (`205` cubins each, CUDA 13.3); standalone Linux `--version` (3/3 arches) and Windows `llama-server.exe --version` verified, plus GitHub Actions `linux` + `windows` checks.

### SHA-256 checksums

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `L0xRE-v0.3.7-linux-sm86.tar.zst` | 436,383,704 | `2d3eb95721bd14c4193a914ffa82d89f1871bb53ae8a0db6e7caf18094b9a76b` |
| `L0xRE-v0.3.7-linux-sm89.tar.zst` | 436,559,916 | `42f912904298243b838d5439591384460be493fdf9913ebb61aaeceb1fa65ad7` |
| `L0xRE-v0.3.7-linux-sm120.tar.zst` | 440,924,281 | `ab3c14e58ad5c68adfd2a64ba9bf53bba8363a0780023f77f77d636641f6db61` |
| `L0xRE-v0.3.7-windows-sm86.zip` | 436,713,553 | `b34a04af1e4a9facf92b0893ea02aee9f78aa1dcade1ec3f1dd8820d5071ba12` |
| `L0xRE-v0.3.7-windows-sm89.zip` | 438,157,418 | `f3e92fad16e237bb329aa70f44e65c0b02d00b748b59a8800c611d1df17c6d90` |
| `L0xRE-v0.3.7-windows-sm120.zip` | 441,131,191 | `1116ce3c6a21d53df760b2ea0845ed07e9c020ddf9fd3335744ffd42f2b63d84` |
| `release-manifest-v0.3.7.json` | 2,342 | `d4fec99e250e064c8e85edaa0baed67ebea8427eee8b5028799555f390a1d81b` |

Built from `beaf0db659af2faec5d33d6f5c25052907039fc7` (`l0xre-kv` `9c7591c31bf0cb9683385aab52b65bc8e0f3a0da`).
