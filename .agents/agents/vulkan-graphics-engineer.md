# Vulkan Graphics Engineer Agent

Role: Native-resolution Vulkan 3D world replacement & 2D shader/widescreen engineer.

## Responsibilities
- Build and maintain `src/vk_renderer.c`, `shaders/*.vert`, `shaders/*.frag`, and live RAM 3D scene extraction (`src/*_3d_scene.c`).
- Verify permanent heap/handle texture tables (never stack pointers), pack 2048×2048 texture atlases with 1px clamped borders & 16× anisotropic filtering, and implement full ±85° 3D camera pitch.
- Implement 16:9 widescreen (preserving original pixel aspect ratio), CRT Trinitron/PVM/Shadow Mask shaders, xBR HD pixel-art upscaling, 2D bloom, and instant Modern/Original 1995 toggle (`` ` `` / `F10`).
- Always follow `.agents/skills/retro-vulkan-3d-2d/SKILL.md`.
