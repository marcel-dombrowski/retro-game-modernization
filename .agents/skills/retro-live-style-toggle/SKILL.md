---
name: retro-live-style-toggle
description: Optional Halo-Anniversary / Diablo-II-Resurrected style instant live toggle button (keyboard + controller) that switches seamlessly on the very next frame between Modernized Graphics/HUD/Audio and Original Retro Presentation.
---

# Live Classic ↔ Modern Style Toggle (Optional Feature)

## Purpose
Give players an optional, instantaneous, zero-reload button (like *Halo Anniversary* or *Diablo II: Resurrected*) that flips between the **Modernized Presentation** and the **Authentic Original Presentation** at any moment during gameplay — great both for nostalgia and for side-by-side visual QA.

Games using the toolkit can adopt this skill or omit it depending on project scope.

## Default Bindings
- **Keyboard**: `` ` `` (backtick/tilde) and/or **`F10`** (never conflicts with `WASD` or classic RPG hotkeys; ignored while typing in text inputs).
- **Controller**: **`RT`** (Right Trigger) or **`View` + `Menu`** chord (configurable).
- **In-Game Options**: Mirror as a toggle row (`STYLE: MODERN HD / ORIGINAL`) in the Modern Options tab.

## State Contract (`bool g_classic_mode`)
Keep a single authoritative boolean (`g_classic_mode`, default `false`) checked purely at the **presentation / HUD / audio output boundary** — never alter gameplay simulation, physics, saves, or coordinates when toggling!

### What Switches Immediately on Toggle
| Subsystem | Modern Mode (`g_classic_mode == false`) | Original Mode (`g_classic_mode == true`) |
|---|---|---|
| **3D / Isometric Renderer** | Native-res Vulkan/DX12 3D or HD-2D isometric (±85° camera, 16× aniso, dynamic lights, FSR/DLSS) | Original software framebuffer (e.g. 360×192 / 320×200) inside original borders/pillars |
| **2D Filters & Effects** | User's chosen shader (xBR HD / CRT / Sharp), 2D bloom, 2D zoom, minimap | Raw crisp nearest-neighbor (or authentic CRT/LCD), bloom OFF, zoom `1.0x`, minimap OFF |
| **HUD / Chrome** | Borderless transparent floating portraits, contextual hover prompts, Xbox/KBM glyphs | Original carved stone bar / status HUD untouched |
| **3D Comfort Overlays** | User's comfort settings (vignette, fixation dot, compass) | All modern overlays OFF |
| **Audio (Optional)** | Modern remastered / orchestral / MSU-1 audio + TTS | Original FM/OPL3/XMIDI/PSG audio (optional link) |

## UX Polish
- Show a brief 1.5-second non-intrusive toast on switch: `"GRAPHICS: ORIGINAL 1995"` / `"GRAPHICS: MODERN VULKAN HD"`.
- Preserve exact camera position, yaw, active menu/dialogue, and player movement across the switch so there is **zero stutter, zero black frame, and zero state loss**.
- When switching from Modern 3D (`±85°` pitch) to Original 2.5D raycaster, clamp the classic horizon cleanly without losing the stored `g_pitch_3d` (or reset smoothly on return).
