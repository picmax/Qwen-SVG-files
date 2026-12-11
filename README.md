# Qwen-SVG-files

A collection of **Qwen-SVG scene files** — single, hand-editable SVG documents that
carry everything in one file: vector artwork, animation, synchronized subtitles and
a spoken voice track. Open one in a browser, click once, and the scene replays with
sound, driven by the embedded audio clock.

Format and player originate from the official repository:
**[QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)** — all credit for the file
format, the audio codec and the embedded player goes to that project. This repo only
hosts scenes authored against it.

## Contents

| File | What it is |
|---|---|
| [`pelican-bike-climb.svg`](pelican-bike-climb.svg) | A pelican riding a bicycle up a hill while saying *"It is so tiring... help me"* — animated wheels, pedaling legs, scrolling terrain, sweat drops, timed subtitles and a synthesized tired voice (3.81 s) |

## The four pillars of the format

One SVG file contains all four layers:

1. **CodeImage** — the vector scene inside `<svg>`: gradients, shapes, `data-object-id` /
   `data-role` groups (rider, wheels, crank, beak, sweat drops, …).
2. **CodeVideo** — CSS keyframe animations in an inline `<style>` block. The embedded
   player pauses them and drives every animation from `AudioContext.currentTime` via
   `requestAnimationFrame`, so motion stays locked to the audio.
3. **CodeLanguage** — subtitle cue groups (`g-subtitle-patch-cue-*`) whose opacity is
   patched by `steps(1,end)` keyframes timed to the speech.
4. **CodeAudio** — a `<metadata id="av-export-audio">` block containing a CDATA-wrapped
   mini-SVG with the audio encoded in the repository's MDCT codec
   (profile `mdct-r16000-h512-q9-legacybg`: 16 kHz, 512-sample hop, q9 quantization).
   The copied player JS decodes it back to PCM with the Web Audio API on playback.

## How the pelican scene was made

Everything below was authored from scratch against the format; the player/decoder script
is copied verbatim from the official example (`examples/01doreameng.svg`).

- **Voice.** The two utterances ("It is so tiring...", "Help me.") were rendered with a
  neural TTS service (`edge-tts`, `en-US-GuyNeural`, slowed −22 % and pitched −14 Hz for
  a tired delivery), spliced with a synthesized breath sigh in between. Onset/end times
  of each utterance were measured from the waveform to place the subtitles and the
  beak-flap animation.
- **Audio encoding.** A custom MDCT encoder writes the voice into the repository's codec
  stream: 50 % overlap-add MDCT with a windowed analysis projection, per-band q9
  quantization, chunking that respects the decoder's bin edges, and integer dB gains so
  the strict decoder regex accepts it. Reconstruction matches the source at ~19 dB SNR
  (verified by decoding through the repository's own JS decoder in a headless browser).
- **Animation.** A Python scene builder emits the whole SVG:
  - wheels/crank spin, terrain scroll and body bob as plain CSS keyframes;
  - the **legs use two-bone inverse kinematics** (hip → knee → pedal) solved at 25 stops
    per scene and baked into `transform` keyframes, with a counter-rotating foot group so
    the webbed feet stay level on the pedals; a static `transform` attribute keeps the
    legs attached in renderers without CSS animation support;
  - the beak flaps along keyframes generated from the speech amplitude envelope;
  - subtitle windows and scene duration come from the measured speech timeline
    (`marks.json`), so text, audio and motion share one clock.
- **Verification.** XML parse check, headless-Edge load (player reports
  `data-audio-state="playing"`), CSSOM probe confirming every keyframe rule parses,
  and paused negative-`animation-delay` scrub renders for deterministic stills/GIF.

## Using a scene

Open the `.svg` directly in a browser (or from the raw URL). Click once to unlock audio;
the player decodes the embedded stream and drives all motion from the audio clock.

## Original project

- [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) — format spec, audio codec,
  example scenes and the embedded player used by every file in this repository.