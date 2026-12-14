---
name: retro-console-static-recomp
description: Statically recompile SNES (65816), Sega Mega Drive/Genesis (68000), Sega CD (Dual 68000 + ASIC), Game Boy / GBC (SM83), and Game Boy Advance (ARM7TDMI) ROMs/ISOs into standalone native Linux & Windows executables with Vulkan/DX12 widescreen, HD Mode 7, LCD/CRT shaders, and modern controls.
---

# Console & Handheld Static Recompilation (SNES, Genesis, Sega CD, GB/GBC/GBA)

## Legal & Distribution Rule
Just like PC retro ports, **never commit ROMs, BIOS dumps, ISOs, extracted tiles/audio, or lifted `gen/*.c` output** to Git. Users always supply their own legal ROM/ISO dump at build time via `install.sh` (Linux) or `install.ps1` (Windows), which verifies the ROM hash, runs the static lifter locally, and compiles a standalone native executable.

---

## 1. Platform Target Matrix

| Console / Handheld | Main CPU(s) | Memory / Banking | Graphics / Audio Hardware | Key Modernization Wins |
|---|---|---|---|---|
| **SNES / Super Famicom** | 65816 (16-bit) + SPC700 (audio) | LoROM / HiROM / ExHiROM + optional SA-1 / SuperFX | PPU (Modes 0–7, 4 BG layers, 128 sprites, HDMA) + 8-ch BRR DSP | True 16:9 widescreen tilemaps, **native 4K Vulkan/DX12 Mode 7** with 16× aniso, MSU-1 CD audio, zero slowdown |
| **Sega Mega Drive / Genesis** | Motorola 68000 + Z80 (sound) | Flat 4 MB ROM + SRAM / SSF2 mapper | VDP (2 BG planes + Window, 80 sprites, H-Blank splits) + YM2612 FM + SN76489 PSG | True 16:9 widescreen (40→54+ tiles wide), zero sprite-per-scanline flicker, crisp FM/PCM audio, 120 FPS scroll interpolation |
| **Sega CD / Mega-CD** | Dual 68000 (Main + Sub) | PRG-RAM + Word-RAM (1M/2M mode) + ISO9660 `.bin/.cue` | Genesis VDP + **Sega CD ASIC** (hardware affine rotation/scaling) + Ricoh RF5C164 8-ch PCM + CD-DA | Native 4K GPU ASIC scaling/rotation, instant CD loads, lossless CD-DA / FLAC tracks, widescreen FMV/gameplay |
| **Game Boy / Game Boy Color** | Sharp SM83 (8-bit) | 16 KB ROM banks via MBC1 / MBC3 / MBC5 | 160×144 PPU (BG + Window + 40 sprites, GBC 8×4-color palettes) + 4-ch APU | True 16:9 expanded camera viewport, authentic GBC/DMG subpixel LCD shader or HD xBR, 60→120 FPS sprite smoothing |
| **Game Boy Advance** | ARM7TDMI (32-bit ARM + 16-bit Thumb) | Flat 32 MB ROM (`0x08000000`) + EWRAM/IWRAM + BIOS SWI | 240×160 PPU (Modes 0–5, affine BG/sprites, alpha/mosaic) + 4-ch PSG + 2 DirectSound DMA | Native 16:9 / 4K affine Mode 2/Mode 7, GBA LCD color correction + subpixel grid, high-quality uncompressed audio mixer |

---

## 2. Bank-Aware Static Lifting Pipeline (`tools/*_lifter.py`)

1. **Header & Bank Discovery**
   - Strip copier headers (e.g. 512-byte `.smc` SNES header), parse internal checksum/mapping (LoROM vs HiROM, MBC type, 68K vector table, GBA ROM header), and verify SHA-256 against supported revisions.
   - Discover reachable code via recursive descent from reset/NMI/IRQ/VBlank/HBlank vectors + jump-table analysis + optional runtime trace coverage (to catch indirect function pointers).
2. **Code Generation (`gen/bank_*.c` + `gen/dispatch.c`)**
   - Lift each basic block / function into portable C99/C++20 keyed by `(bank, pc)` (or flat 32-bit address on 68K/GBA).
   - **Critical**: Preserve exact flags/carry semantics (65816 `M`/`X` 8-vs-16-bit accumulator/index mode tracking!, 68K supervisor/user stack, ARM/Thumb state bit `T`, SM83 half-carry `H` for `DAA`).
   - Keep a **lightweight fallback interpreter** ONLY for self-modifying RAM routines or dynamically loaded overlays (e.g., Sega CD Sub-CPU PRG-RAM code loaded from ISO at runtime).
3. **High-Level Hardware Shims (Replace Slow Cycle-Stepping Where Safe)**
   - **Audio**: Run the sound CPU (SPC700 / Z80 / GBA DirectSound) either via a fast native DSP mixer or high-level audio hooks, mixed at 44.1/48 kHz in SDL2 (with optional MSU-1 / orchestral soundtrack drop-in!).
   - **BIOS / Math**: Implement GBA `SWI` calls (`Div`, `Sqrt`, `ArcTan2`, `LZ77UnComp`, `CpuFastSet`) and Sega CD `BIOS` / `CDD` calls natively in C for instant zero-latency execution.
   - **Raster / Scanline Effects**: Latch per-scanline scroll/palette/HDMA register writes into a per-line uniform buffer consumed by the Vulkan/DX12 PPU shader — preserving water ripples, parallax skies, and split-screen HUDs at native 4K!

---

## 3. Modernizing Console Visuals & Gameplay on Vulkan / DX12

- **True Widescreen (16:9 / 21:9)**:
  - Expand the PPU/VDP horizontal render window beyond the original `256px` / `320px` / `160px` / `240px` width using the live VRAM tilemap and OAM sprite table, while keeping HUD/status layers anchored cleanly to screen edges or corners.
  - Lift original sprite-per-scanline hardware limits (eliminating 16-bit sprite flicker!).
- **Native 4K Affine / Mode 7 / Sega CD ASIC**:
  - Instead of software-rasterizing Mode 7 or Sega CD ASIC planes at 240p, pass the live affine matrix `(A, B, C, D, X0, Y0)` and tilemap directly to a **Vulkan/DX12 4K perspective shader** with 16× anisotropic filtering!
- **Display Shaders (`F2`)**:
  - **Home Consoles (SNES / Genesis / Sega CD)**: CRT Trinitron, Flat PVM, Shadow Mask, Sharp-Bilinear, HD xBR.
  - **Handhelds (GB / GBC / GBA)**: Authentic **DMG olive / GBC / GBA LCD subpixel grid** with accurate handheld gamma/color-space correction, plus Sharp & xBR.
  - **Instant Live Toggle (`` ` `` / `F10`)**: Switch anytime between Modern Widescreen HD and authentic Original aspect/CRT/LCD!
- **Modern QoL & Cross-Platform**:
  - Native **Xbox / PlayStation / Switch controller** support via `SDL_GameController`, remappable buttons, instant save states (`F5`/`F9`), optional rewind buffer, and **static standalone builds for both Linux (Vulkan) and Windows (DX12 / Vulkan)**.
