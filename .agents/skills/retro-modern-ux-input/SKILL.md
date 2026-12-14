---
name: retro-modern-ux-input
description: Modernize classic RPG controls and UX — unrestricted mouse, FPS mouselook + WASD strafing, borderless transparent HUD, native pixel-art hover cursors, docked Options integration, Quicksave/Autosave, and context-aware Xbox controller support.
---

# Modern UX, HUD & Input Engineering

## 1. Unrestricted Mouse & Clean FPS Mouselook + WASD
- **Bypass DOS Mouse Traps**: Classic games frequently clamp the cursor inside dialogs/chat boxes (e.g. `Push_MA` bounds). Override the clamp bounds to full framebuffer dimensions so the cursor can always move freely.
- **3D Mouselook + WASD Trap (CRITICAL)**:
  - Many 1990s engines stamp every keyboard event with `(Mouse_X, Mouse_Y)` and only route 3D movement keys (`Customkeys_3D`) when `(Mouse_X, Mouse_Y)` is **inside the 3D viewport**!
  - **Never park `(Mouse_X, Mouse_Y)` outside the 3D viewport** to hide the cursor — instead, keep `(Mouse_X, Mouse_Y)` centered in the 3D viewport and hide the software cursor via the engine's own `Mouse_hidden` counter (set to `100` while captured, `0` when released).
  - Never push bare modifier keys (like Alt `0x38` for strafing) into the `INT 16h` BIOS key buffer; write them directly to the game's raw key-state table instead.
  - Check module stack depth carefully: walking modules often increment `Module_stack_index` from `1` to `2` while active — keep 3D capture and fullscreen 3D active during movement modules!
  - Filter OS `ev.key.repeat` events for held movement keys.

## 2. Borderless Transparent Floating HUD (3D & 2D)
- During 3D and 2D exploration, crop out heavy 1990s stone borders/status slabs and present the pure world viewport.
- Read the game's **raw transparent portrait sprites** from RAM (skipping palette index `0`) and composite ONLY the character silhouettes + slim borderless live health bars centered at the bottom.
- Route left/right clicks on floating portraits straight back to the game's original party slot coordinates so character sheets, inventory, and right-click context menus work natively.

## 3. Native-Style Hover Cursors & Contextual Prompts
- Query the game's own NPC/event hover functions periodically (e.g. every 50ms) and swap to custom 16×16 pixel-art cursors built using the **game's own UI palette** (Talk bubble, Grab hand, Examine glass, Use item), plus show a clean top-center interaction prompt pill (`RMB: TALK`, `RMB: EXAMINE`).

## 4. Docked Options Integration & Quicksave / Autosave
- **Never clutter the title screen with stray floating buttons.** Detect when the game's real Options window is open and dock a sleek tab bar (`CLASSIC | MODERN | TTS | VOICES`) directly onto it.
- Implement `F5` Quicksave (Slot 99), `F9` / `Shift+F5` Quickload, and configurable periodic Autosave (Slot 98) by invoking the game's own save/load routines cleanly.

## 5. Context-Aware Xbox Controller Support (`SDL_GameController`)
- Never settle for a clunky virtual mouse. Branch on live game state (`3D explore`, `2D explore`, `dialogue`, `menu`, `inventory/combat`):
  - **3D**: Left Stick walk/strafe, Right Stick ±85° analog look, `A` interact, `X` examine, `Y` inventory, `LB/RB` cycle party, `View` map, `Menu` pause.
  - **2D**: Direct Left Stick 8-way walk + proximity auto-target with `(A)` prompt for nearby NPCs/interactables.
  - **Menus/Grid**: D-Pad cell/row snapping + `A` confirm + `B` back + `LB/RB` tabs.
