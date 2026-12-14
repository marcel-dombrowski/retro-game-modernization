---
name: retro-audio-tts
description: Replace 1990s DOS audio drivers (Miles AIL/32, Sound Blaster, OPL3, XMIDI/MIDI) with native SDL2 audio and hook offline multi-voice neural TTS (Kokoro-82M) into all in-game dialogue paths.
---

# Native Audio & Multi-Voice Neural TTS

## 1. Native Audio Replacement (`src/audio_sdl.c`)
- **Hook the sound driver API directly** (e.g., Miles Sound System AIL/32 `AIL_init_sample`, `AIL_start_sample`, `AIL_init_sequence`, `AIL_start_sequence`, or Sound Blaster DMA / AdLib OPL3 ports) instead of emulating flaky legacy hardware IRQs.
- **Common PCM Signedness Trap**: Most 1990s DOS 8-bit digital SFX (`.VOC`, `SAMPLES*.XLD`, Sound Blaster DMA) are **UNSIGNED 8-bit PCM (`0..255`, silence = `128`)**, NOT signed `int8_t`! Always inspect actual silence bytes in the sample archive first (`(sample - 128) / 128.0f`).
- **Music Synthesis**: Parse XMIDI/MIDI sequences into an in-process polyphonic synth (or SoundFont/OPL3 synth) mixed cleanly alongside digital SFX and TTS in one 44.1 kHz stereo SDL2 audio callback.
- **Sensible Default Mix**: Keep music (~`0.30`) and SFX (~`0.22`) balanced so SFX never drown out music, and apply smooth automatic ducking (`0.35x`) while TTS speech is playing.

## 2. Offline Multi-Voice Neural TTS (`src/tts_engine.c`, `tts/tts_worker.py`)
- **Worker Process Architecture**: Spawn a persistent background Python worker running **Kokoro-82M** (`kokoro-v1.0.int8.onnx` + `voices-v1.0.bin`, ~320ms latency, 100% offline) over stdin/stdout pipes, streaming 24 kHz float PCM into an SDL2 ring buffer (resampled to 44.1 kHz).
- **Hook ALL Dialogue Paths**: Classic RPGs typically have **3 separate text pipelines**:
  1. Interactive NPC conversations (`dialogue.c`)
  2. Map event text boxes (`events.c`)
  3. Scripted cutscenes / intros (`script.c`)
  Inspect and hook **all of them** so cutscenes don't fall back to a single narrator voice!
- **Per-Character Voice Assignment**:
  - Read the active speaker's Name, Gender, and Race/Portrait ID from live character structs in guest RAM.
  - Deterministically assign a matching voice from Kokoro's 28 English voices (female/male, American/British) and persist overrides in `~/.config/<game-linux>/voices.ini`.
  - Allow live voice cycling & preview in the in-game Options → `VOICES` tab.
- **Immediate Cancellation**: Cancel/flush queued speech immediately when the player clicks to advance or closes a dialogue box so speech never overlaps or trails behind.
