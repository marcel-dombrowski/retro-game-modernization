---
name: retro-clean-distribution
description: Package a retro game modernization repository legally and cleanly with bring-your-own-game install.sh, strict .gitignore rules, and reproducible CMake/Ninja/SPIR-V builds.
---

# Clean Legal Distribution & Packaging

## Rules
1. **Zero Copyrighted Content in Git**
   - Never commit original executables (`.EXE`, `.COM`, `.DLL`), data archives (`.XLD`, `.GOG`, `.BIN`, `.CUE`, `.CC`, `.PAK`), extracted art/icons/audio, or lifted game code (`gen/`).
   - Never commit build artifacts (`build/`), Python virtual environments (`tts/.venv/`), or downloaded neural TTS model weights (`tts/models/`).
   - Start every new repo from `templates/gitignore.template`.

2. **Bring-Your-Own-Game `install.sh`**
   - Start from `templates/install.sh.template`.
   - Accept the user's legal game directory as an argument or interactive prompt, verify the required original executable exists, then:
     1. Run the static lifter (`tools/x86_lifter.py`) to generate `gen/` locally.
     2. Compile shaders to embedded SPIR-V (`tools/embed_spv.py`) and build the native binary with CMake + Ninja, baking `ALBION_DATA_DIR` / `<GAME>_DATA_DIR` as the default data path.
     3. Optionally set up the offline Kokoro-82M TTS venv + model download (`--no-tts` to skip).
     4. Optionally install a Linux `.desktop` launcher (`--no-desktop` to skip).

3. **Verification Before Pushing**
   - Run `git status` and `git ls-files` to verify **zero** binary assets, `.exe`, `gen/`, `build/`, or `tts/models/` files are tracked.
   - Test a clean end-to-end `./install.sh /path/to/game --no-tts --no-desktop` run to confirm any user can build from a fresh clone.
