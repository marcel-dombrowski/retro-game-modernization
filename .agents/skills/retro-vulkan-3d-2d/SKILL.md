---
name: retro-vulkan-3d-2d
description: Build a native-resolution SDL2 + Vulkan renderer with embedded SPIR-V shaders that replaces 1990s software 2.5D/3D raycasters and adds widescreen, CRT/xBR shaders, 2D bloom, and instant Modern/Original graphics toggling.
---

# Vulkan 3D Replacement & 2D Graphics Modernization

## Architecture
Use **SDL2 (`SDL_WINDOW_VULKAN`) + Vulkan 1.1+ + `glslc` embedded SPIR-V** (`templates/embed_spv.py`) with three pipelines inside one render pass (color + depth):
1. **`pipe_2d`**: Opaque fullscreen/aspect quad for 2D presentation (`quad2d.vert` + `quad2d.frag`).
2. **`pipe_3d`**: Depth-tested, anisotropic-filtered native-resolution 3D world (`world3d.vert` + `world3d.frag`).
3. **`pipe_overlay`**: Alpha-blended overlay (`quad2d.vert` + `overlay.frag`) for borderless transparent portraits, HUD, compass, comfort vignette, and menus over the 3D world.

## Replacing a 1990s Software 2.5D/3D Raycaster with Native-Res Vulkan 3D
1. **Read Live World State Directly from Guest RAM**
   - Locate the game's live 3D camera struct (`Player_X`, `Player_Y`, `Camera_angle`, `Camera_height`, `Wall_height`, `Square_size`), map header (`Map_width`, `Map_height`, tile grid), wall/floor/ceiling/object definitions, sky panorama, and dynamic NPC list.
   - **Trap to avoid**: Never rely on stack-allocated pointer tables created inside a render function! Always dereference permanent heap/static tables or `MEM_HANDLE` entries.
   - **Verify with a 1-line diagnostic**: Print `map_w x map_h`, `floors`, `walls`, `objs`, and `sky` counts on map load to confirm every asset type resolved.
2. **Texture Atlas (`2048×2048` BGRA8)**
   - Pack all active map floors, walls (including live composited overlays like doors/windows/vines), 3D objects/NPCs (palette index `0` → `alpha = 0`), and sky panorama into one atlas.
   - Always pad every atlas tile with a **1px clamped border** so bilinear/16× anisotropic filtering never bleeds across neighboring tiles.
   - Refresh the atlas on map change, palette hash change, or every ~12 frames for palette cycling / animated water.
3. **True 3D Camera & Geometry**
   - Use standard Vulkan perspective projection (Y-flipped clip space, depth `[0..1]`) with **full ±85° vertical pitch** — completely eliminating 2.5D Y-shearing look limits!
   - Emit floor/ceiling quads, exposed wall faces (culling internal wall-to-wall faces to prevent Z-fighting), camera-facing upright billboards for objects/NPCs (`alpha < 0.5 discard`), and a 360° sky cylinder + zenith cap so looking straight up is seamless.
   - Match each map's original distance fog color & falloff.

## 2D Modernizations
- **True 16:9 Widescreen**: Expand the game's internal screen width (e.g. `360×240` → `480×240`) while keeping the original `8:9` CRT pixel aspect ratio so you see more map tiles on left/right with zero stretching.
- **Shaders (`F2` cycle)**: Nearest, Linear, Sharp-Bilinear, **CRT Trinitron**, **CRT Flat PVM**, **CRT Shadow Mask**, and **HD Pixel-Art (xBR-inspired diagonal smoothing)**.
- **2D Atmospheric Bloom**: Subtle luminance-thresholded radial glow around bright lights/consoles/torches/water.
- **2D Camera Zoom**: Smooth `1.0x`–`1.8x` zoom on mouse wheel during 2D exploration.
- **3D Motion-Sickness Comfort Suite**: Optional dynamic turn/move peripheral vignette, center fixation dot, subtle top heading compass, and 30° snap-turn.
- **Instant Live Toggle (`` ` `` / `F10`)**: Switch instantaneously on the very next frame between **Modern Vulkan HD** and **Original 1995 Graphics + Stone HUD**.
