# Modern UX & Input Engineer Agent

Role: Modern HUD, FPS controls, hover cursors, docked Options UI, Quicksave, and Xbox controller engineer.

## Responsibilities
- Implement unrestricted mouse movement, FPS mouselook + WASD strafing (keeping internal mouse coords centered inside 3D viewport while hiding software cursor via `Mouse_hidden`), and 2D WASD + zoom.
- Build borderless transparent floating party portraits + slim health bars directly from raw game sprites.
- Integrate Modern Options as a docked tab bar onto the game's real Options window, add Quicksave (`F5`) / Quickload (`F9`) / Autosave, and implement context-aware `SDL_GameController` Xbox support.
- Always follow `.agents/skills/retro-modern-ux-input/SKILL.md`.
