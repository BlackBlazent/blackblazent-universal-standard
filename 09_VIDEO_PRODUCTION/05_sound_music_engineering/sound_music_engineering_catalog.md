# Sound & Music Engineering for Video Production

## 1. Purpose

This guide covers original music, sound effects, UI sounds, Foley, dialogue, voiceover, audio processing, audio-reactive animation, synchronization, mixing, mastering and delivery.

## 2. Skill and tool ecosystem references

Relevant tool/workflow areas:
- `elevenlabs` — AI voice, speech and sound generation.
- `remotion` — audio integration into React video compositions.
- `ffmpeg` — audio extraction, conversion and processing.
- `music-sync` — synchronize motion to music.
- `audio-reactive` — drive animation using audio analysis.
- `sound-design` — design and layer sound effects.
- `music-composition` — compose music for video.
- `voiceover-production` — create and process narration.
- `audio-mixing` — mix multiple sources.
- `audio-mastering` — prepare final audio.
- `sfx-generation` — generate sound effects.
- `synthesized-audio` — generate audio programmatically.

These are generic skill areas; availability and capabilities depend on connected tools and installed software.

## 3. Music composition and generation

- `/music-compose` — compose original music.
- `/music-generate` — generate music assets.
- `/music-arrangement` — arrange sections.
- `/music-structure` — define intro, verse, chorus, outro or other structure.
- `/music-loop` — create seamless loops.
- `/music-extend` — extend a composition.
- `/music-remix` — create alternate arrangements.
- `/music-tempo` — control tempo.
- `/music-key` — set musical key.
- `/music-chord-progression` — create chord progressions.
- `/music-melody` — compose melodies.
- `/music-harmony` — create harmonies.
- `/music-bassline` — create basslines.
- `/music-drums` — create drum patterns.
- `/music-percussion` — generate percussion.
- `/music-orchestration` — arrange orchestral elements.
- `/music-ambient` — create atmospheric music.
- `/music-cinematic` — create cinematic scores.
- `/music-electronic` — create electronic music.
- `/music-corporate` — create corporate background music.
- `/music-inspirational` — create uplifting music.
- `/music-dramatic` — create dramatic music.
- `/music-epic` — create epic trailer music.
- `/music-minimal` — create minimalist music.
- `/music-tension` — create suspense music.
- `/music-resolution` — create musical resolution.
- `/music-stinger` — create short musical endings.
- `/music-ident` — create short brand audio identities.
- `/music-logo` — create sonic logos.

### Music brief fields

When composing or generating music, define:
- Intended use and emotional function.
- Genre/style and reference characteristics (without copying protected recordings).
- Tempo/BPM and meter if known.
- Key or tonal center if relevant.
- Duration and required edit points.
- Instrumentation and arrangement density.
- Energy curve and musical structure.
- Vocal/instrumental requirements.
- Loopability and ending behavior.
- Stem requirements.
- File format, sample rate and bit depth.
- Usage rights/licensing status.

## 4. Cinematic sound effects

### Main SFX workflows

`/sfx-impact`, `/sfx-boom`, `/sfx-hit`, `/sfx-whoosh`, `/sfx-riser`, `/sfx-downlifter`, `/sfx-sweep`, `/sfx-reverse`, `/sfx-explosion`, `/sfx-crash`, `/sfx-bass-drop`, `/sfx-stinger`, `/sfx-transition`, `/sfx-tension`, `/sfx-drone`, `/sfx-ambience`, `/sfx-rumble`, `/sfx-thunder`, `/sfx-lightning`, `/sfx-fire`, `/sfx-smoke`, `/sfx-wind`, `/sfx-rain`, `/sfx-water`, `/sfx-debris`, `/sfx-metallic`, `/sfx-glass`, `/sfx-magic`, `/sfx-energy`, `/sfx-portal`, `/sfx-glitch`, `/sfx-static`, `/sfx-futuristic`.

Functions include impacts, movement, transitions, suspense, ambience, environmental sound, material sounds and designed effects.

## 5. UI and interaction sounds

`/ui-click`, `/ui-hover`, `/ui-toggle`, `/ui-switch`, `/ui-notification`, `/ui-success`, `/ui-error`, `/ui-warning`, `/ui-loading`, `/ui-progress`, `/ui-complete`, `/ui-pop`, `/ui-slide`, `/ui-expand`, `/ui-collapse`, `/ui-dropdown`, `/ui-message`, `/ui-send`, `/ui-receive`, `/ui-upload`, `/ui-download`, `/ui-typing`, `/ui-search`, `/ui-scan`, `/ui-ai-response`, `/ui-terminal`.

Design sounds to be short, clear, non-fatiguing and consistent. Avoid overusing sound on every minor interface event.

## 6. Foley and realistic sound

`/foley-footsteps`, `/foley-clothing`, `/foley-objects`, `/foley-doors`, `/foley-glass`, `/foley-paper`, `/foley-metal`, `/foley-plastic`, `/foley-typing`, `/foley-machinery`, `/foley-environment`, `/foley-human`.

Foley supports believable movement and object interaction. Match material, scale, environment, distance and perspective.

## 7. Voiceover and dialogue engineering

`/voiceover-generate`, `/voiceover-record`, `/voiceover-edit`, `/voiceover-cleanup`, `/voiceover-enhance`, `/voiceover-eq`, `/voiceover-compress`, `/voiceover-de-ess`, `/voiceover-denoise`, `/voiceover-normalize`, `/voiceover-sync`, `/voiceover-timing`, `/voiceover-pacing`, `/voiceover-pitch`, `/voiceover-speed`, `/voiceover-spatial`, `/voiceover-multilingual`, `/voiceover-subtitles`, `/dialogue-isolation`, `/speaker-detection`, `/speech-transcription`.

Functions: generate/record/edit narration; clean noise; enhance intelligibility; equalize; compress; de-ess; normalize; synchronize; control pacing; detect speakers; transcribe and subtitle.

## 8. Audio processing and effects

`/audio-eq`, `/audio-compression`, `/audio-limiting`, `/audio-gate`, `/audio-expansion`, `/audio-de-esser`, `/audio-de-noise`, `/audio-de-reverb`, `/audio-de-echo`, `/audio-de-click`, `/audio-de-clip`, `/audio-reverb`, `/audio-delay`, `/audio-echo`, `/audio-chorus`, `/audio-flanger`, `/audio-phaser`, `/audio-distortion`, `/audio-saturation`, `/audio-exciter`, `/audio-stereo-width`, `/audio-panning`, `/audio-pitch-shift`, `/audio-time-stretch`, `/audio-reverse`, `/audio-fade`, `/audio-crossfade`, `/audio-resample`, `/audio-quantization`.

Understand that processing order matters. Use corrective processing before creative effects where appropriate, and avoid excessive processing that degrades intelligibility or introduces artifacts.

## 9. Audio-reactive video engineering

`/audio-reactive`, `/beat-detection`, `/bpm-detection`, `/onset-detection`, `/transient-detection`, `/frequency-analysis`, `/fft-analysis`, `/waveform-analysis`, `/spectrogram`, `/bass-reactive`, `/mid-reactive`, `/treble-reactive`, `/amplitude-reactive`, `/kick-reactive`, `/snare-reactive`, `/vocal-reactive`, `/particle-audio-sync`, `/text-audio-sync`, `/scene-audio-sync`, `/transition-audio-sync`, `/camera-audio-reactive`, `/visualizer`.

Functions:
- Analyze amplitude, RMS, peaks and frequency bands.
- Detect beats, onsets and transients.
- Generate waveform and spectrogram data.
- Map audio features to scale, opacity, position, particles, typography, camera movement or scene transitions.
- Smooth noisy analysis values to avoid jitter.
- Account for audio latency and render-time determinism.

## 10. Music synchronization and editing

`/music-sync`, `/beat-sync`, `/cut-on-beat`, `/transition-on-beat`, `/text-on-beat`, `/logo-on-beat`, `/impact-sync`, `/music-structure-detection`, `/intro-detection`, `/chorus-detection`, `/drop-detection`, `/breakdown-detection`, `/outro-detection`, `/music-marker-generation`, `/music-edit`, `/music-looping`, `/music-crossfade`, `/music-ducking`, `/music-automation`.

Functions: align cuts, text, transitions and visual impacts to musical events; detect sections; generate markers; edit music to duration; loop and crossfade; duck under dialogue.

## 11. Mixing and mastering

`/audio-mix`, `/audio-bus`, `/audio-routing`, `/audio-stems`, `/music-master`, `/video-master`, `/loudness-metering`, `/true-peak`, `/integrated-lufs`, `/short-term-lufs`, `/momentary-lufs`, `/dynamic-range`, `/peak-normalization`, `/loudness-normalization`, `/true-peak-limiting`, `/stereo-check`, `/phase-check`, `/mono-compatibility`, `/clipping-detection`, `/silence-detection`, `/mix-balance`, `/final-audio-export`.

Mixing should preserve hierarchy:
1. Dialogue/voiceover when speech is central.
2. Music as emotional and rhythmic support.
3. SFX as accents and storytelling details.
4. Ambience as environmental continuity.

Do not assume one loudness target for every destination. Select delivery specifications from the platform/client requirement, and measure integrated loudness and true peak.

## 12. Asset library structure

Organize reusable audio assets into:
1. Music — beds, loops, stingers, stems, cinematic, ambient, electronic, orchestral.
2. Cinematic SFX — impacts, booms, whooshes, risers, drops, explosions, glitches, energy, atmosphere.
3. UI Sounds — click, hover, notification, typing, success, error, upload/download.
4. Foley & Environment — footsteps, doors, clothing, nature, weather, machinery.
5. Voice & Dialogue — narration, voiceovers, dialogue, character voices and recordings.
6. Synthesized Audio — oscillators, synthesizers, procedural music and generated sound.
7. Audio Visualizers — waveforms, spectrums, equalizers and audio-reactive graphics.

### Asset metadata

For each asset, track:
- Stable asset ID and filename.
- Category and descriptive tags.
- Duration.
- Sample rate and bit depth.
- Channel count/layout.
- Peak and loudness metadata where available.
- Loop points, edit points and transient markers where relevant.
- Source/generation method.
- License/rights and usage restrictions.
- Version and provenance.
- Intended use and notes.

## 13. Audio technology reference

- Web Audio API — browser-native audio processing and synthesis.
- Tone.js — synthesis, sequencing and effects.
- Howler.js — audio playback and spatial audio.
- ElevenLabs — AI voice/audio generation, subject to service capabilities and rights.
- FFmpeg — audio extraction, conversion, mixing and filtering.
- Essentia — music information retrieval and audio analysis.
- Meyda — real-time audio feature extraction.
- LAME — MP3 encoding.
- SoundTouch — time stretching and pitch shifting.
- RNNoise — noise suppression.
- Rubber Band Library — time stretching and pitch shifting.
- AudioWorklet — custom low-latency browser audio processing.

## 14. Audio QA checklist

- Dialogue is intelligible and not masked by music.
- No clipping or unintended distortion.
- No abrupt edits, clicks or pops.
- Fades and crossfades are smooth.
- Music and SFX align with visual events.
- Audio does not drift against video.
- Stereo phase and mono compatibility are acceptable.
- No unintended silence or missing channels.
- Loudness and true peak meet the requested delivery specification.
- Rights/licensing are documented.
- Final rendered file is listened to, not merely waveform-checked.
