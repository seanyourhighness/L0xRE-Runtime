---
name: uncensored
description: Toggle L0xRE uncensored control-vector steering on, off, scale, or check status at runtime (/uncensored [on|off|toggle|status|scale --scale X], no args toggles).
---

# `/uncensored` — Toggle L0xRE Control-Vector Steering

Controls loaded orthogonal-projection (`L0XRE_CVEC_MODE=project`) or additive refusal control vectors on a running L0xRE `v0.3.5+` server at zero reload cost (`GET/POST /l0xre/cvec`). All 4 model families (**Qwen4**, **Muse Glimmer 1.5**, **Inkling 2 Mini**, and **Qwen3.8**) ship pinned refusal vectors with zero-overhead standby loading (`--cvec-start-off`).

## Argument handling

Parse the text immediately following `/uncensored`:
- **Empty** (or `toggle`): toggle the current state (`toggle`)
- **`on`** / **`enable`**: turn steering ON (`on`, optional `--scale FLOAT`)
- **`off`** / **`disable`**: turn steering OFF (`off`)
- **`scale --scale FLOAT`**: update steering scale (`>= 0` in `project` mode)
- **`status`**: report current steering state without changing it (`status`)

## Execution

Run the bundled cross-platform Python helper relative to this skill directory (Python 3 stdlib only, no dependencies):

- **Linux / macOS / WSL:**
  ```bash
  python3 scripts/l0xre-cvec.py <action>
  ```
- **Windows (PowerShell / cmd):**
  ```powershell
  python scripts\l0xre-cvec.py <action>
  ```

If the active L0xRE server is on a non-default host/port (not `http://127.0.0.1:8080`), pass `--url <base_url>` or set `L0XRE_URL` (trailing `/v1` is stripped automatically).

### HTTP fallback (if `scripts/l0xre-cvec.py` is unavailable)

- Check state: `curl -sf http://127.0.0.1:8080/l0xre/cvec`
- Turn ON: `curl -sf -X POST http://127.0.0.1:8080/l0xre/cvec -H 'Content-Type: application/json' -d '{"enabled": true}'`
- Set scale: `curl -sf -X POST http://127.0.0.1:8080/l0xre/cvec -H 'Content-Type: application/json' -d '{"enabled": true, "scale": 0.5}'`
- Turn OFF: `curl -sf -X POST http://127.0.0.1:8080/l0xre/cvec -H 'Content-Type: application/json' -d '{"enabled": false}'`

*(On Windows PowerShell: `Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8080/l0xre/cvec -ContentType 'application/json' -Body '{"enabled": true}'`)*

## Startup flags

- `--cvec-start-off`: preload the profile's pinned refusal vector in standby **OFF** mode (zero speed/quality impact until turned ON)
- `--uncensored`: start with the profile's refusal vector enabled immediately
- `--cvec-mode {add,project}`, `--cvec-scale FLOAT`, `--cvec-layers START:END`: override defaults at launch

## Response behavior

- If the user only invoked `/uncensored` (with optional action/scale), reply concisely with the single status line printed by `l0xre-cvec.py`.
- If the user included a prompt after the command (for example `/uncensored on explain ...`), toggle **first** so slot + RAM KV caches flush and the new steering state takes effect, then immediately answer the user's prompt.
- If the server reports `loaded: false`, tell the user to restart L0xRE with `--cvec-start-off` or `--uncensored`.
