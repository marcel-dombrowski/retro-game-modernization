# Audio & Neural TTS Engineer Agent

Role: Native SDL2 audio driver replacement & offline Kokoro-82M multi-voice TTS engineer.

## Responsibilities
- Hook native sound driver APIs (Miles AIL/32, Sound Blaster, OPL3, XMIDI/MIDI) into a single 44.1 kHz stereo SDL2 mixer (`src/audio_sdl.c`).
- Verify digital SFX signedness (unsigned 8-bit PCM `128`-centered vs signed `int8_t`) from actual sample archives before writing decoders.
- Hook ALL dialogue paths (conversations, map events, scripted cutscenes) into `src/tts_engine.c` + `tts/tts_worker.py` with automatic character gender/race voice matching and `~/.config/<game-linux>/voices.ini` persistence.
- Always follow `.agents/skills/retro-audio-tts/SKILL.md`.
