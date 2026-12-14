---
name: retro-cross-platform-dx12-upscaling
description: Cross-compile retro game modernizations as standalone executables for Linux (Vulkan) and Windows (DirectX 12 / Vulkan) with temporal motion vectors, depth buffers, and AMD FSR / NVIDIA DLSS / Intel XeSS integration.
---

# Cross-Platform Linux & Windows Builds (DX12, Vulkan, FSR & DLSS)

## 1. Platform-Neutral Runtime & Static Builds
Keep the lifted CPU core (`src/cpu.c`, `gen/*.c`), OS shims (`src/dos.c`), and scene extraction (`src/*_scene.c`) **100% standard C99** with a thin platform layer (`src/platform_posix.c` / `src/platform_win32.c`):
- **Linux**: GCC/Clang + Ninja + SDL2 + Vulkan 1.3/1.4 (`glslc` → embedded SPIR-V).
- **Windows (Native MSVC or MinGW-w64 cross-compile from Linux)**:
  - Use CMake presets (`windows-msvc-release`, `windows-mingw-static`) with static CRT (`/MT` on MSVC, `-static -static-libgcc` on MinGW) and static SDL2 so the output is a **single portable `.exe`** with zero missing-DLL errors.
  - Replace POSIX `clock_gettime` / `mkdir` / `popen` with `QueryPerformanceCounter` / `_mkdir` / `CreateProcess` in `src/platform_win32.c`.
  - Keep `install.ps1` alongside `install.sh` so Windows users can point to their legal GOG/Steam/CD install folder and build automatically.

## 2. Unified Render Hardware Interface (`src/gfx_rhi.h`)
Abstract the GPU backend behind a small RHI so game scene code never touches Vulkan or D3D12 directly:
- **`vk_backend.c`** (Linux & Windows): Vulkan 1.3+ (`SDL_WINDOW_VULKAN`), dynamic rendering / render passes, embedded SPIR-V via `glslc`.
- **`dx12_backend.c`** (Windows): Direct3D 12 (`d3d12.lib`, `dxgi.lib`, `SDL_SysWMinfo` → `HWND`), root signatures, descriptor heaps, upload ring buffer, and HLSL Shader Model 6.x compiled via `dxc` into embedded DXIL headers.
- Both backends expose the exact same `gfx_present_2d(...)` and `gfx_present_3d(...)` interface.

## 3. Integrating Modern GPU Upscalers (AMD FSR 3/4, NVIDIA DLSS, Intel XeSS)
Modern temporal upscalers and frame generators (**AMD FidelityFX SDK — FSR 3/4**, **NVIDIA Streamline SDK — DLSS Super Resolution / Ray Reconstruction / Frame Generation**, **Intel XeSS**) require **4 specific render targets** from the 3D pipeline:
1. **Color Buffer** (rendered at internal target resolution, e.g. 50%–67% of 4K, HDR `R16G16B16A16_FLOAT` preferred).
2. **Depth Buffer** (reverse-Z `D32_SFLOAT` recommended for precision).
3. **2D Screen-Space Motion Vectors (`R16G16_FLOAT`)**:
   - In `world3d.vert`, pass both `curr_mvp` and `prev_mvp` (plus per-object previous world transform for moving NPCs/billboards).
   - Output `motion_xy = (curr_ndc.xy - prev_ndc.xy) * 0.5` in the G-buffer / motion-vector attachment!
4. **Sub-Pixel Camera Jitter**:
   - Offset the projection matrix (`m[8]`, `m[9]`) every frame using a **Halton (2, 3)** sequence scaled by `1.0 / render_res`, and pass the exact jitter `(jx, jy)` + `delta_time_ms` + `near/far/fov` into the FSR/DLSS dispatch call!

### Practical Integration Tips
- **When to use FSR / DLSS**: Best when rendering **native 3D worlds, HD-2D lit isometric scenes, dynamic shadows, or PBR/ray-traced lighting** at 1440p/4K (giving huge frame rates, rock-solid temporal anti-aliasing with zero texture shimmer, and optional Frame Generation).
- **When NOT to use temporal upscaling**: Classic 2D pixel-art mode (keep 2D UI, text, and pure 2D maps on CRT / xBR / Sharp-Bilinear shaders, and run the upscaler **before** compositing crisp native-res HUD/portraits/text!).
- **Runtime SDK Loading**: Dynamically load `amd_fidelityfx_dx12.dll` / `sl.interposer.dll` (via `LoadLibrary` / `dlopen`) when present, with graceful automatic fallback to native Vulkan/DX12 rendering when absent — never make proprietary vendor DLLs a hard build blocker.
