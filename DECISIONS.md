# Decisions

- 2026-10-03 — Speech pipeline: Qwen3-ASR + Gemma 4 + Pocket TTS on three local llama/tts servers, CPU only, no cloud — the device must work offline with no account (README)
- 2026-10-03 — ENIGMA puzzles are made, checked, read and scored by code (`app/puzzles.py`); the model only hosts and never invents or grades puzzles — 2-4B models can't do letter-level wordplay (README "How it works")
- 2026-10-03 — ENIGMA research audio/transcripts stay local (`research/`, gitignored); the host's manner is a composite (`app/puzzle/STYLE.md`), never an impression of the radio hosts or their signature lines — copyright and fairness (commit fcbccc0)
- 2026-10-03 — Fast mode (E2B) is the better ENIGMA host than smart mode (E4B) — measured: faster and less gushing (README "ENIGMA")
- 2026-10-03 — CPU only by default; the Adreno GPU path (`RV_LLM_GPU`) is an off-by-default option needing a separate kit — on 8 GB it gave no conversational speedup and cost ~3 GB (README "The GPU option")
- 2026-10-03 — Python 3 standard library only, no pip dependencies; device-side scripts are POSIX sh — ROCKNIX has no Python package manager and no guaranteed bash (since the prototype c373cf9; written down in AGENTS.md 2026-11-15)
- 2026-10-08 — One app with modes switched by SELECT or voice, replacing separate persona launchers; new features go in as `Mode` subclasses in `app/modes/`; `RV_PERSONA`/`RV_START_GAME` stay working for old launchers and tests — simpler to ship and extend (PR #1)
- 2026-10-08 — General Chat's host is named after the model family ("Gemma", "Qwen"), not a spec code; the UI still shows E2B fast / E4B smart — owner's choice (PR #1)
- 2026-10-08 — Smart mode (E4B) stays available on 8 GB and the installer downloads it by default (`--no-smart` skips); a 10 GB+ gate was tried the same day and reverted — it fits, with little margin (PRs #2, #3)
- 2026-10-09 — Servers and models come from llamatalk, pinned by commit; models go to its shared per-device directory — other handheld apps reuse the same gigabytes (PR #4)
- 2026-10-09 — Releases are draft GitHub releases from `main` built by `build/release.sh`, with a one-file on-device Ports installer for users without ssh — gamepad-only install (PRs #5, #6)
- 2026-11-16 — UI stays a terminal app in `foot` at ~10 fps; instrumentation (state, timings, memory, battery) is a feature, not debug output — CPU is shared with three servers (PRODUCT.md, DESIGN.md, commit bd69722)
