# Retro Game Modernization Toolkit

Reusable **agent instructions, skills, subagent roles, and build templates** for statically recompiling and modernizing classic **PC (DOS/Win32)** and **console/handheld (SNES, Sega Mega Drive/Genesis, Sega CD, Game Boy / Color / Advance)** games into native 64-bit Linux & Windows executables with **Vulkan / DirectX 12 3D & HD-2D isometric rendering, FSR / DLSS upscaling, widescreen, HD Mode 7, CRT/LCD/xBR shaders, modern audio, offline neural TTS, and native Xbox controller support**.

> **Legal / Copyright Policy**: This toolkit and any game modernization repository built with it **never** contain copyrighted game binaries, assets, music, scripts, or lifted game code. End users always supply their own legal copy (e.g., GOG / CD-ROM) at install/build time via `install.sh`.

---

## What's Inside

```text
retro-game-modernization/
├── AGENTS.md                           # Universal engineering & verification rules for AI agents
├── README.md                           # This guide
├── .agents/
│   ├── skills/
│   │   ├── retro-static-recomp/                # PC binary lifting (DOS/4GW LE/LX, MZ, Win32 PE) -> C99 + OS shims
│   │   ├── retro-console-static-recomp/        # Console/handheld lifting (SNES, Genesis, Sega CD, GB/GBC/GBA)
│   │   ├── retro-vulkan-3d-2d/                 # Native-res Vulkan 3D replacement + 2D widescreen/CRT/xBR/bloom
│   │   ├── retro-cross-platform-dx12-upscaling/# Windows DX12 / static builds + motion vectors + FSR/DLSS/XeSS
│   │   ├── retro-isometric-to-3d/              # Oblique/isometric (Ultima VII) -> HD-2D isometric or full 3D
│   │   ├── retro-audio-tts/                    # Native SDL2 audio (Miles/SB/MIDI) + Kokoro-82M multi-voice TTS
│   │   ├── retro-modern-ux-input/              # FPS mouselook, WASD, borderless HUD, hover cursors, Xbox pad
│   │   ├── retro-live-style-toggle/            # Optional instant Classic <-> Modern live toggle button (KBM + pad)
│   │   └── retro-clean-distribution/           # Legal bring-your-own-game install.sh & .gitignore hygiene
│   └── agents/
│       ├── recompiler-architect.md             # PC static binary lifting & DOS/DPMI/OS shim specialist
│       ├── console-recomp-architect.md         # SNES/Genesis/Sega CD/GB/GBC/GBA static recompilation specialist
│       ├── vulkan-graphics-engineer.md         # Vulkan/DX12 3D world reconstruction & 2D shader specialist
│       ├── audio-tts-engineer.md               # Audio driver replacement & multi-voice neural TTS specialist
│       └── ux-input-engineer.md                # Modern HUD, input, options integration & controller specialist
└── templates/
    ├── embed_spv.py                    # Compile GLSL 450 shaders via glslc into embedded C header
    ├── gitignore.template              # Clean .gitignore blocking all copyrighted/generated outputs
    └── install.sh.template             # Bring-your-own-game installer & CMake/Ninja builder
```

---

## Using This Toolkit in a New Game Repo

Link this repository as a **Git submodule** inside `.agents/` so AI coding agents (Antigravity, Claude Code, Codex, Cursor, etc.) automatically discover its skills, agents, and rules:

```bash
git init -b main
git submodule add https://github.com/marcel-dombrowski/retro-game-modernization.git .agents/retro-game-modernization
git commit -m "chore: add retro-game-modernization toolkit submodule"
```

When cloning a game repo that uses this submodule:
```bash
git clone --recurse-submodules <your-game-repo-url>
```

To pull the latest toolkit improvements into any game repo:
```bash
git submodule update --remote .agents/retro-game-modernization
```

---

## Recommended Modernization Workflow

1. **Static Recompilation & Boot (`retro-static-recomp`)**:
   - Inspect executable format (`LE`/`LX` DOS/4GW, `MZ` 16-bit DOS, or `PE` Win32) and archive formats (`XLD`, `CC`, `PAK`, `ISO9660 .gog`).
   - Lift executable code to portable chunked C99 and implement minimal OS/BIOS/DPMI/file/timer shims.
   - Verify clean boot to title screen and in-game map via `--headless --frames N`.
2. **Vulkan Graphics & 3D/2D Modernization (`retro-vulkan-3d-2d`)**:
   - Build SDL2 + Vulkan backend with embedded SPIR-V shaders.
   - Add true 16:9 widescreen (preserving original pixel aspect ratio), CRT Trinitron/PVM/Shadow Mask shaders, HD xBR upscaling, 2D bloom, and instant Modern/Original 1995 toggle (`` ` `` / `F10`).
   - For 2.5D/3D engines, read live map/camera/texture/NPC structs directly from guest RAM to render the 3D world at native 1080p/1440p/4K with 16× anisotropic filtering and full ±85° vertical pitch.
3. **Native Audio & Multi-Voice Neural TTS (`retro-audio-tts`)**:
   - Hook sound driver calls (Miles AIL/32, Sound Blaster, OPL3/XMIDI) directly into native SDL2 audio.
   - Hook all dialogue/script/event text paths into an offline Kokoro-82M TTS worker with per-character gender/race voice assignment.
4. **Modern UX, Controls & Controller Support (`retro-modern-ux-input`)**:
   - Add unrestricted mouse movement, FPS mouselook + `WASD` strafing, borderless transparent floating HUD, contextual hover cursors & prompts, docked Modern Options tab inside the game's real Options menu, Quicksave/Quickload/Autosave, and context-aware Xbox controller support.
5. **Clean Legal Packaging (`retro-clean-distribution`)**:
   - Ship only original source code, lifters, shaders, and `install.sh` — never original game assets or lifted `gen/` output.
