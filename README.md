# Melody Sampler

This is Melody Sampler, a melodic sampler for VCV rack. You load in a melodic or bass sample and play it with a sequencer or module of your choice. I made this because I wanted to explore playing melody samples in VCV rack, but didn't have anything accessible to do this with, so I made this. It was vibe coded with AI, open code specifically. I am not a software developer and I do not claim to be. If you are a user, feel free to enjoy this plugin, and if you are a developer and feel that you can improve it in any meaningful way, then feel free to submit your contributions for review.

An accessible 8-slot polyphonic melodic sampler for VCV Rack, built
RackAccess-first. Each slot plays samples as pitched instruments: root note
and pitch-tracking amount, ADSR envelope, loop with crossfade, reverse,
time stretch, polyphony limiting, and high-quality playback — with matching
CV inputs throughout — plus a stereo mix output alongside the eight
individual slot outputs. The melodic sibling of Drum Sampler. Samples load
from the module context menu.

## Using Melody Sampler with VoiceOver and RackAccess

Tab order follows the panel slot rows, then the global section. Every slot
has the same dedicated controls, spoken as “Slot N …”:

- **Slot N Pitch CV** and **Slot N Gate** inputs (polyphonic-capable): the
  slot plays chromatically from pitched gates, with per-note velocity from
  the polyphonic gate channels.
- **Slot N Root Note** — the MIDI note at which the sample plays at pitch
  (spoken in MIDI note numbers), with **Slot N Root Note CV** to modulate it.
- **Slot N Pitch Tracking** — 0–100%: how much the sample follows pitch CV
  away from the root (100% = full 1V/octave tracking, 0% = one-shot sample
  pitch regardless of gate pitch).
- **ADSR envelope:** **Attack**, **Decay**, **Sustain**, **Release** (seconds
  for times, percent for sustain), each with a matching CV input.
- **Slot N Loop** with **Slot N Start**, **Slot N End**, and **Slot N
  Crossfade** loop points (percent), plus **Slot N Reverse**.
- **Slot N Polyphony** — maximum simultaneous voices for the slot (global
  **Polyphony** knob sets the overall cap; per-slot CV included).
- **Slot N Time Stretch** (×0.25–×4, spoken as multiplier), **Slot N Volume**,
  **Slot N Mute**, and **High Quality** (global switch plus per-slot CV;
  cubic interpolation playback).

Matching CV inputs per slot: Pitch CV, Gate, Velocity CV, Volume CV, Start
CV, End CV, Attack CV, Decay CV, Sustain CV, Release CV, Crossfade CV, Mute
CV, Reverse CV, Root Note CV, Pitch Tracking CV, Polyphony CV, High Quality
CV, and Time Stretch CV.

**Loading samples:** open the module context menu — **Slot 01–08: Load
sample…** opens a file picker, **Clear sample** unloads. On macOS, **Paste file path from clipboard** loads a file path copied in your file manager (Finder on macOS, Explorer on Windows, copied URI/path on Linux where xclip or wl-paste is available). On macOS decoding uses AudioToolbox; on
Windows/Linux, WAV decoding uses the bundled dr_wav loader.

**Outputs:** **Slot 1–8 Audio** individual outputs, plus **Mix Left** and
**Mix Right** stereo mix.

## Controls reference (per slot, ×8, unless noted)

| Control | Range | Default | Spoken value |
|---|---|---|---|
| Root Note | MIDI 0–127 | 60 | MIDI note number |
| Pitch Tracking | 0–100% | 100% | percent |
| Attack / Decay / Release | 0–5 s | 0.01 / 0.1 / 0.2 s | seconds |
| Sustain | 0–100% | 100% | percent |
| Start / End / Crossfade | 0–100% | 0% / 100% / 0% | percent |
| Polyphony (slot and global) | 1–16 voices class | 1 | voice count |
| Time Stretch | ×0.25–×4 | ×1 | multiplier |
| Volume | 0–2 | 1 | percent display |
| Loop / Reverse / Mute | Off / On | Off | On/Off |

## Ports (per slot ×8, plus globals)

Pitch CV, Gate, Velocity CV, Volume CV, Start CV, End CV, Attack CV, Decay
CV, Sustain CV, Release CV, Crossfade CV, Mute CV, Reverse CV, Root Note CV,
Pitch Tracking CV, Polyphony CV, High Quality CV, Time Stretch CV inputs;
Audio output. Globals: Polyphony knob, High Quality switch, Mix Left/Right
outputs.

## Building from source

Requirements: [VCV Rack](https://vcvrack.com/) 2.x and the
[Rack SDK](https://vcvrack.com/downloads/) for your platform, plus GNU Make and a
C++11 compiler. This plugin has no extra dependencies.

```
export RACK_DIR=/path/to/Rack-SDK
make            # build plugin.dylib / plugin.dll / plugin.so
make dist       # create dist/MelodySampler-<version>-<os>-<cpu>.vcvplugin
make install    # build and install into your Rack user plugins folder
```

On Windows, build inside MSYS2 (mingw64 shell) with the Windows Rack SDK.
GitHub Actions builds all four packages (macOS x64 and ARM64, Windows x64,
Linux x64) on every push; pushing a tag such as `v2.0.0` publishes them as a
GitHub Release (the tag must match the version in `plugin.json`).

## Installation

Manual install: unzip the `.vcvplugin` package into Rack’s user plugins folder
(`Documents/Rack2/plugins-mac-arm64/` on macOS ARM64, `plugins-win-x64/` on
Windows, `plugins-lin-x64/` on Linux), then restart Rack. Or use `make install`
when building from source.

## Licence and origins

Melody Sampler is free software under the **GNU General Public License v3.0 or
later** (see the `LICENSE` file). Bundled component: `src/dr_wav.h` (dr_libs
WAV loader, public domain or MIT-0), used for sample decoding on
Windows/Linux.
