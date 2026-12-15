# VidPrompt Documentation: Video to Prompt Generator for Seedance, Veo 3 & Kling

This engineering handbook chapter documents reproducible client-side workflows for [Prompt engineering](https://en.wikipedia.org/wiki/Prompt_engineering) using [VidPrompt](https://vidprompt.app/).

## Overview

Free AI video to prompt generator. Turn clips or frames into shot-by-shot timelines & JSON for Seedance 2.5, Veo 3.1, Kling 3.0, Wan, LTX-2.5 & Runway.

## Functional Specification

| Component | Resource Link | Technical Focus |
| --- | --- | --- |
| Core Workspace | [VidPrompt](https://vidprompt.app/) | Video to Prompt Generator for Seedance, Veo 3 & Kling |
| Dedicated Workflow A | [DopeRef Video Prompt Guide](https://vidprompt.app/doperef-video-prompt) | Format Picture and Video reference prompts for CCP6/DopeRef (3.95 GB ComfyUI LoRA & 21GB/40GB UNETs, 99-tensor FL2VA+Ref |
| Dedicated Workflow B | [DWD UltraFrame Video Prompt](https://vidprompt.app/dwd-ultraframe-video-prompt) | Write 3-step (2+1) & 4-step (3+1) prompts for Relic-Studios/DWD-UltraFrame (2.55 GiB Zero-VAE 1080p/2K MiniMax H3 Ref2VA |
| Reference Standard | [Prompt engineering (Wikipedia)](https://en.wikipedia.org/wiki/Prompt_engineering) | Domain terminology and baseline concepts |

## Key Capabilities & Edge Cases

### 1. What VidPrompt extracts from every clip

Local browser keyframe decoding · Unlimited sample clips included

### 2. Shot & Framing

What VidPrompt extracts from every clip Generic captions produce flat AI videos. Our video to prompt engine decomposes visual rhythm into four concrete production layers that modern video models actually obey.

### 3. Camera Grammar

Separates establishing wides, tight character close-ups, macro inserts, and cut boundaries with explicit timecodes.

### 4. Lighting & Physics

Translates motion into single-axis camera verbs—slow dolly-in, 180-degree orbit, crane pull-out, or locked tripod—paired with lens focal length.

## Operational Notes

- **Focused execution (DopeRef Video Prompt Guide):** Local browser keyframe decoding · Unlimited sample clips included
- **Verification & comparison (DWD UltraFrame Video Prompt):** Local browser keyframe decoding · Unlimited sample clips included
- **Reproducibility:** Always capture a baseline pass on [VidPrompt](https://vidprompt.app/) before tweaking secondary sliders, units, or export presets.

---
*Part of the Web Tools Engineering Handbook — independent browser-side documentation for [VidPrompt](https://vidprompt.app/).*
