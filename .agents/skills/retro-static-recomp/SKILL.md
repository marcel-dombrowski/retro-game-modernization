---
name: retro-static-recomp
description: Statically recompile 1990s DOS/4GW (LE/LX), 16-bit DOS (MZ), or early Win32 (PE) game executables into portable 64-bit C99 with minimal OS/BIOS/DPMI shims and virtual CD-ROM mounting.
---

# Static Recompilation of Classic Games

## Goal
Lift a classic game executable into portable, native 64-bit C99 (`gen/chunk_*.c` + `gen/dispatch.c`) running inside a thin, deterministic runtime (`src/cpu.c`, `src/dos.c`) so we have full in-process access to live game RAM, state, and hooks.

## Step-by-Step Procedure

1. **Identify Executable & Media Layout**
   - Check binary format:
     - **DOS/4GW / CauseWay / PMODE/W**: Watcom `LE`/`LX` linear executable embedded after an `MZ` stub (e.g. *Albion*, *Realms of Arkania: Shadows over Riva*, *System Shock*).
     - **16-bit Real-Mode DOS**: `MZ` segmented executable with overlays (e.g. *Might & Magic IV/V: World of Xeen*, *Realms of Arkania: Blade of Destiny / Star Trail*, *Eye of the Beholder*).
     - **Early Win32**: `PE` executable using DirectDraw / WinMM / DirectSound.
   - Check CD-ROM / archive layout:
     - GOG releases often ship a raw `MODE2/2352` ISO image (`game.gog` + `game.ins`). Implement a lightweight virtual ISO9660 reader (`src/iso9660.c`) hooked into `INT 2Fh` (MSCDEX) and `INT 21h` file open so the game reads CD files directly without needing `mount` or root privileges.

2. **Build the Static Lifter (`tools/*_loader.py`, `tools/x86_lifter.py`)**
   - Parse object/segment tables, apply fixups/relocations to a flat guest address space (e.g. `+0x00200000` for 32-bit LE), and emit `gen/image_data.c` (initial RAM image).
   - Lift instructions into chunked C99 functions (`gen/chunk_00.c` .. `gen/chunk_NN.c`) with a central address-to-chunk lookup table (`gen/dispatch.c`).
   - Keep a fallback interpreter (`x86_interp_step`) for rare/uncommon instructions (such as `IDIV`, `CDQ`, `ENTER 0xC8`, string ops, FPU ops) and **log any unhandled opcode with its exact `EIP`** so missing opcodes are caught immediately.
   - Insert periodic poll checkpoints (`if (--c->poll_countdown == 0) cpu_periodic_poll(c);`) on backward branches so UI events, audio, and clean exit never starve.

3. **Implement Minimal OS / BIOS / DPMI Shims (`src/dos.c`)**
   - **DPMI (`INT 31h`)**: Selector management, extended memory bump allocator, real-mode interrupt call simulation (`0x0300`), and IRQ vector hooks (`INT 08h` timer, `INT 09h` keyboard).
   - **DOS (`INT 21h`)**: Case-insensitive POSIX path resolution (translating `\` → `/` and mapping CD-ROM drive letters to `iso9660`), file open/read/write/seek/findfirst/findnext, and memory allocation.
   - **PIT Timer (`0x40`/`0x43`) & BDA (`0x046C`)**: Drive authentic game timing from `clock_gettime(CLOCK_MONOTONIC)` with an optional speed multiplier (`1.0x / 1.5x / 2.0x`) — never tie game speed to CPU loop rate!
   - **Keyboard (`INT 16h` + Port `0x60` + `IRQ 09h`) & Mouse (`INT 33h`)**: Maintain both the BIOS key ring buffer AND the game's raw scancode key-state array.

4. **Verification Gate**
   - Add `--headless --frames N --dump-frame out.ppm` and `--map N --x X --y Y` flags early.
   - Verify boot to Title Screen and direct jump to both 2D and 3D gameplay maps with zero unhandled opcodes and clean exit.
