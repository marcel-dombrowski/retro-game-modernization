# Retro Game Modernization — Agent Engineering Rules

Follow these rules whenever reverse-engineering, statically recompiling, or modernizing a classic game:

## 1. Copyright & Legal Hygiene
- **Never commit copyrighted game files** (`.EXE`, `.COM`, `.DLL`, `.XLD`, `.GOG`, `.BIN`, `.CUE`, `.CC`, `.PAK`, `.VOC`, `.WAV`, `.MID`, `.SMK`, extracted art/icons, or lifted `gen/*.c` output) to Git.
- Every repository must require the user's own legal installation via an `install.sh` (or `ALBION_DATA_DIR` / `<GAME>_DATA_DIR` build variable) and keep all generated artifacts in `.gitignore`.
- Never modify files inside the user's original game directory; keep all port/modernization files isolated in the port directory.

## 2. Verify Live RAM & Runtime Facts — Never Guess
- **Never guess memory addresses, struct offsets, or audio/pixel formats** from symbol names or nearby variables. Always verify them in the disassembled/lifted code AND confirm with a live headless diagnostic dump (e.g., checking actual player coordinates, map dimensions, sample signedness, or module depth).
- Beware **stack-allocated pointer tables** that are only valid during a single render call (always prefer permanent heap/static tables or `MEM_HANDLE` dereferences).
- Check **all sibling code paths** (for example, dialogue often flows through separate `events`, `scripts/cutscenes`, and `conversation` functions — hook all of them).

## 3. Keep Original Gameplay 100% Intact
- Replace **presentation, audio, and input** cleanly at the engine boundary while keeping the game's original logic, collisions, quests, triggers, scripts, combat math, and save format intact.
- Always provide an **instant live toggle** (e.g. `` ` `` / `F10`) between Modern Graphics/HUD and authentic Original Graphics/HUD so regressions are immediately obvious.

## 4. Performance, Responsiveness & Clean Exit
- Throttle presentation cleanly (30–60+ FPS) and never busy-spin a CPU core without pacing.
- Always handle `SDL_QUIT`, `SDL_WINDOWEVENT_CLOSE`, `Alt+F4`, and `Ctrl+Q` with a clean shutdown of TTS workers, audio threads, Vulkan/SDL, and file handles (never require `SIGKILL`).
- Verify every major change with an automated headless smoke test (`--headless --frames N`) before asking the user to test manually.

## 5. Modern UX Standards
- Integrate modern settings into the **game's own Options menu** (e.g., via a docked tab bar) rather than cluttering the title screen with stray floating buttons.
- Persist all user settings (`config.ini`) and per-character TTS voices (`voices.ini`) under `$XDG_CONFIG_HOME/<game-linux>/` or `~/.config/<game-linux>/`.
- Keep all player-facing text and install instructions clear and accessible for non-developers.
