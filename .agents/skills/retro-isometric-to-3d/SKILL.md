---
name: retro-isometric-to-3d
description: Upgrade classic oblique/isometric RPGs (such as Ultima VII Black Gate & Serpent Isle, Ultima VIII, Fallout 1/2, Arcanum, Dark Sun) into true HD-2D isometric or full free-camera 3D while preserving 100% of original game logic, schedules, and scripts.
---

# Modernizing Classic Isometric & Oblique Games (e.g., Ultima VII)

## Why Classic Isometric Games Benefit Huge from GPU Reconstruction
Games like **Ultima VII** use a fixed 45° oblique top-down 2D projection (`screen_x = world_x - world_z * 4`, `screen_y = world_y - world_z * 4`) at 320×200 VGA where roofs, walls, and tall objects look skewed and the viewport feels cramped. Because we run the original game engine (Usecode, NPC schedules, combat, inventory, physics, eggs/triggers) natively in-process, we can read live world chunks & objects directly from RAM and render them in **true HD-2D Isometric** or **full 3D**!

## Two Target Visual Modes (Toggleable Live!)

### Mode A: True Modern HD-2D Isometric (Octopath / Diablo II: Resurrected Style)
1. **Live World Extraction**:
   - Read active map chunks (`16×16` tiles), static fixed objects (`IFIX`), dynamic interactive objects (`IREG` — doors, furniture, loot, torches, NPCs with live `(x, y, z)` coordinates and animation frames), and shape tables (`SHAPES.VGA`).
2. **Corrected Camera & Smooth Zoom**:
   - Replace the skewed 1992 oblique projection with a clean **true orthographic or low-FOV perspective isometric camera** (`35°–45°` pitch, optional smooth `Q`/`E` 90° or free orbit rotation, and mouse-wheel zoom).
3. **Modern Lighting, Shadows & Atmosphere**:
   - Spawn real **dynamic GPU point lights** on every active torch, fireplace, brazier, streetlight, and spell effect!
   - Drive global directional sunlight color/angle from the game's live **in-game clock** (golden sunrise, bright noon, warm sunset, cool moonlight night!).
   - Smoothly **alpha-fade roofs and upper floors** above the player's current Z-level when walking indoors.
   - Add crisp **contact shadows / soft shadow maps**, animated reflective water, and subtle bloom/depth-of-field.

### Mode B: Full Free-Camera 3D Reconstruction
1. **Procedural 3D Geometry from 2D Shape Metadata**:
   - Every isometric object already has 3D bounding dimensions `(tile_x, tile_y, tile_z)` in the engine's shape info table (`TFA.DAT` / `SHPDIMS.DAT`)!
   - Extrude ground tiles into terrain/floor meshes, walls into textured 3D blocks, roofs into pitched/flat 3D roofs, and furniture/props into textured 3D boxes or camera-facing HD billboards.
   - Render NPCs and the Avatar as directional 8-way sprite billboards (selecting the exact directional frame based on `camera_yaw - npc_facing`!) or optional 3D models.
2. **Camera & Controls**:
   - Support **smooth 3rd-person orbit camera** OR **1st-person FPS camera** (`WASD` + mouse look + Xbox controller) while feeding movement and raycasted clicks straight back into the game's original tile/object coordinates!
3. **Instant Live Toggle (`` ` `` / `F10`)**:
   - Flip instantaneously between **Original 1992 Oblique VGA**, **HD-2D Isometric**, and **Full 3D** at any moment while keeping the exact same live world state.
