# Retro Voice Chat — handoff

## Mission
Push-to-talk voice chat with local models on a Retroid Pocket Flip 2 (ROCKNIX, CPU only): General Chat,
Retro Gaming (TRIXY), Enigma Puzzles (ENIGMA) and Voice Zork in one app. Done next: release the
November redesign and bring the README's tested-device claims up to date.

## State
- Branch `main` = `origin/main` at `bd69722`. `VERSION` 0.1.0.
- Published: GitHub release `v0.1.0` (2026-10-10, from `7e0d7a0`), assets `retro-voice-chat-aarch64.tar.gz`
  + `.sha256` + `Install-Retro-Voice-Chat.sh` (the one-file Ports installer). Listed in portmart
  (`retro-voice-chat`, hook `install.sh`); portmart has no recorded device run of that listing.
- Unreleased on `main`: the screen redesign (host marquee rail, turn-timing bars, animated title screen with
  three backdrops, ES Ports artwork + `ports/gamelist.py`), foot deprecation-warning fix, AGENTS/PRODUCT/DESIGN docs.
  The redesign and the Ports artwork were run on the 12 GB Flip 2 (2026-11-16).
- Runtime: llamatalk 0.1.0 pinned in `build/build.sh` (`LLAMATALK_COMMIT=d422c0b`); servers on 8091 (ASR),
  8092 (LLM), 8093 (TTS). Models live in llamatalk's shared models directory.
- Other apps run on this install: Rap Machine + Gemma (`mercurious/ug-rap-machine`) uses the llamatalk kit
  under this app's install dir, so moving or renaming that dir breaks it.

## Open problems
1. README "Requirements"/"Status" are stale: they say tested only on ROCKNIX 20260901 with the author's ETK
   kit and that the built-in mic is unpowered on stock ROCKNIX; since then the app ran on a stock
   ROCKNIX 20261001 12 GB Flip 2, where the built-in mic was noted to work. Re-check and rewrite.
2. Redesign not released: devices installing from portmart or the installer still get 0.1.0.
3. The MTP draft head for E4B (`RV_LLM_DRAFT`) has no download source yet (llamatalk `models.txt`), so
   smart mode runs without it.
4. Smart mode (E4B) fits 8 GB with little margin; the 8 GB unit swaps to zram.

## Next steps
1. Re-test on stock ROCKNIX (8 GB and 12 GB, built-in and headset mic); update README Requirements/Status
   and the "What to expect" table if numbers moved.
2. Bump `VERSION`, `build/release.sh` (draft), publish; check the portmart listing installs it on the device.
3. When llamatalk publishes the MTP head source, add it to the installer's smart set.

## Environment
- Build: `build/build.sh` on an arm64 Linux host with podman (`ENGINE=docker` works), output
  `dist/retro-voice-chat-aarch64.tar.gz`. `LLAMATALK_SRC=` must be a clean checkout at the pinned commit.
- Release: `DRY=1 build/release.sh` checks; `build/release.sh` needs a clean tree, HEAD == origin/main and
  `gh auth switch --user mercurious` first. It rejects `__pycache__`, logs, prefs, GGUFs and `192.168.*`.
- Tests: `python3 test/test_puzzles.py` (prints `OK (0 failures)`); `test/test_install.sh` (N/13 passed).
  On device: `test/test_say.sh <label> <prompts.txt>` (typed turns via FIFO `/tmp/retrovoice.ctl`).
- Devices (ssh aliases on the owner's machine): `etk-rig` = 8 GB Flip 2 over USB networking (ETK kernel);
  `flip2-12g` = 12 GB Flip 2, stock ROCKNIX 20261001. Install dir `/storage/games-external/retro-voice-chat`,
  models `/storage/games-external/models`. Dev copies may exist (`enigma-dev`, `rvc-dev`) beside it.
- Gotchas: `pgrep -f retrovoice` matches its own ssh shell (use `ps -o args | grep "[p]ython3.*retrovoice"`);
  `test_say.sh` kills a running app: the owner may be playing, so ask first. EmulationStation rewrites
  `gamelist.xml` from memory when an app exits, dropping artwork added while it ran; install with the app closed.
- `research/` (podcast audio/transcripts for ENIGMA's style) is gitignored and local-only; never commit or quote it.

## Pointers
- `AGENTS.md`: architecture, conventions, identity rules. `README.md`: user docs and measurements.
- `PRODUCT.md`, `DESIGN.md`, `.impeccable/`: product and screen design records.
- `app/puzzle/STYLE.md`: ENIGMA's manner. `DECISIONS.md`: settled choices.
- Runtime: https://github.com/mercurious/llamatalk
