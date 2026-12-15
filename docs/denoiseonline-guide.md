# DenoiseOnline Documentation: Background Noise Remover

This engineering handbook chapter documents reproducible client-side workflows for [Noise reduction](https://en.wikipedia.org/wiki/Noise_reduction) using [DenoiseOnline](https://denoiseonline.online/).

## Overview

Remove background noise from audio and video online free. Full-length WAV export, 15–100 slider, no watermark, no signup. Runs in your browser.

## Functional Specification

| Component | Resource Link | Technical Focus |
| --- | --- | --- |
| Core Workspace | [DenoiseOnline](https://denoiseonline.online/) | Background Noise Remover |
| Dedicated Workflow A | [Hiss & Static Remover Online Free](https://denoiseonline.online/hiss-and-static-remover) | Remove static noise, mic hiss, and 60 Hz hum from audio online free. Hear our diagnostic sample, apply notch + de-hiss c |
| Dedicated Workflow B | [Krisp Alternative Online — Clean Recorded Audio & Video Privately](https://denoiseonline.online/krisp-alternative) | Independent Krisp alternative for already-recorded audio & video: no desktop app, no account, 100% browser-local privacy |
| Reference Standard | [Noise reduction (Wikipedia)](https://en.wikipedia.org/wiki/Noise_reduction) | Domain terminology and baseline concepts |

## Key Capabilities & Edge Cases

### 1. Hear the difference in 9 seconds

Press play and drag the divider left or right to switch seamlessly between the raw 60 Hz hum + room noise track and the browser-cleaned studio voice.

### 2. Listen & Download 4 Real Before / After WAV Samples

Audition four real noise types processed directly by DenoiseOnline’s browser DSP engine — press Play or download both WAV files to verify yourself.

### 3. 1. Podcast Speech + 60 Hz Hum & AC (9.1 s)

44.1 kHz studio male podcast voice with steady 60/120/180 Hz ground-loop hum and room air-conditioner noise, cleaned with default Podcast & Voice settings.

### 4. 2. Outdoor Vlog Wind Rumble (7.1 s)

44.1 kHz female outdoor vlog narration with gusting low-frequency microphone wind buffeting, cleaned using the Outdoor & Wind high-pass + spectral preset.

## Operational Notes

- **Focused execution (Hiss & Static Remover Online Free):** Budget USB mics, high-gain preamps, and ungrounded laptop chargers inject constant 'sssss' white hiss alongside a low electrical buzz. Play this sample to match what you hear in your recording, then clean it below.
- **Verification & comparison (Krisp Alternative Online — Clean Recorded Audio & Video Privately):** Load MP3, WAV, M4A, MP4, or MOV files directly into your browser—ideal for cleaning recordings you already captured on Zoom, phones, or cameras.
- **Reproducibility:** Always capture a baseline pass on [DenoiseOnline](https://denoiseonline.online/) before tweaking secondary sliders, units, or export presets.

---
*Part of the Web Tools Engineering Handbook — independent browser-side documentation for [DenoiseOnline](https://denoiseonline.online/).*
