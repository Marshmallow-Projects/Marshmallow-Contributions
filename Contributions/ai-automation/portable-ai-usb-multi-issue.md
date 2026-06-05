# Fix Intel Mac support, RAM pre-flight check, TLS revocation, Ollama readiness poll, and model preference on re-install

## Repository
- [`techjarves/Portable-AI-USB`](https://github.com/techjarves/Portable-AI-USB)

## Date
- 06-06-2026

## Category
- AI Automation

## Contribution Type
- Bug Fix / Security Improvement

## Problem

Five independent defects across the portable AI USB setup scripts (Windows PowerShell, macOS bash, Linux bash):

**#49 — Intel Mac not supported:** `start-mac.command` hardcoded the AnythingLLM Apple Silicon DMG URL (`AnythingLLMDesktop-Silicon.dmg`). On Intel Macs, the wrong architecture binary was silently downloaded and would fail to launch.

**#46 — No RAM pre-flight check; OOM crash is silent:** No script in the pipeline checked available system RAM before downloading or launching models. When Ollama exhausted memory on start-up its process exited with no actionable message — the user saw only a frozen interface or a cryptic "exit code 2" from a child process.

**#60 — `--ssl-no-revoke` applied to all binary downloads:** All three `curl.exe` calls in `install-core.ps1` (model files, Ollama binary, AnythingLLM installer) carried the `--ssl-no-revoke` flag. This disables OCSP and CRL certificate revocation checks, meaning a MITM attacker presenting a revoked certificate would go undetected — most critically on the executable binary downloads.

**#61 — Fixed sleep instead of Ollama readiness poll:** Every script that backgrounds `ollama serve` immediately followed it with a hardcoded `sleep 3` / `timeout /t 3` / `Start-Sleep -Seconds 5`. On slow hardware this was too short (AnythingLLM connected before Ollama was ready); on fast hardware it wasted time. `install-core.sh` (Linux) already had a correct health-poll loop; none of the other files did.

**#62 — Re-running the installer does not update `OLLAMA_MODEL_PREF`:** The `.env` auto-configuration logic in both `install-core.sh` and `install-core.ps1` had three branches: file missing, file exists with `LLM_PROVIDER=ollama`, file exists with a different provider. The middle branch — taken on every re-run — logged "already configured" and exited without updating `OLLAMA_MODEL_PREF`. Users who re-ran the installer to add a second model had to manually edit `.env` to make AnythingLLM see it.

## Solution

**#49:** Two-line `if/else` on `uname -m` in `start-mac.command` selects `AnythingLLMDesktop-Silicon.dmg` on `arm64` and `AnythingLLMDesktop.dmg` on `x86_64`. Ollama's `ollama-darwin.zip` is a universal fat binary and is unchanged.

**#46:** Added a full RAM check section (Step 4/5) to `linux/preflight-check.sh` that reads `MemTotal` and `MemAvailable` from `/proc/meminfo`, grades available RAM against per-model thresholds (< 4 GB = FAIL, 4–6 GB = WARN, 6–8 GB = WARN, ≥ 8 GB = PASS), and displays a per-model RAM guide. A brief advisory was also added to `start-linux.sh` (via `/proc/meminfo`), `start-mac.command` (via `sysctl hw.memsize`), and `install-core.ps1` (via `Win32_ComputerSystem.TotalPhysicalMemory`). If Ollama's process exits before the readiness poll completes, the launchers now print a specific OOM explanation and exit non-zero.

**#60:** Removed `--ssl-no-revoke` from all three `curl.exe` download calls. No fallback — the flag was a net security downgrade with no safe equivalent.

**#61:** Replaced every fixed sleep with a `curl`/`Invoke-WebRequest` poll that checks `GET http://127.0.0.1:11434/api/tags` once per second (max 30 s) and returns the moment the server responds. Affects `start-linux.sh`, `start-mac.command`, `start-windows.bat`, and `install-core.ps1`.

**#62:** The `LLM_PROVIDER=ollama` branch in `install-core.sh` now uses `sed -i` to rewrite only the `OLLAMA_MODEL_PREF` line; in `install-core.ps1` a multiline `[regex]::Replace` is used. All other user-edited keys (token limit, embedding engine, vector DB) are preserved.

## Outcome

Intel Mac users receive the correct AnythingLLM binary on first run. Users with insufficient RAM see a clear, actionable warning before any download begins and a specific OOM message if Ollama crashes at launch. Binary downloads on Windows are no longer made with revocation checking disabled. Ollama readiness is confirmed by an API health check rather than a fixed sleep, eliminating both the race condition and unnecessary wait. Re-running the installer to add a second model now correctly reflects the new model in `.env` without manual intervention.

No schema changes, no new dependencies, no breaking changes.

## Contribution Links
- PR: https://github.com/techjarves/Portable-AI-USB/pull/63
- Issue / Discussion: https://github.com/techjarves/Portable-AI-USB/issues/49, https://github.com/techjarves/Portable-AI-USB/issues/46, https://github.com/techjarves/Portable-AI-USB/issues/60, https://github.com/techjarves/Portable-AI-USB/issues/61, https://github.com/techjarves/Portable-AI-USB/issues/62
- Commit: https://github.com/ViperNetwork/Portable-AI-USB/commit/204e8cd4097d06443edbabffcf491bce46b100c5
