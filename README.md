---
title: Voice Clone Demo
emoji: 🤠
colorFrom: indigo
colorTo: blue
sdk: gradio
sdk_version: "6.2.0"
app_file: app.py
pinned: false
license: apache-2.0
short_description: Realistic TTS and voice cloning demo
---

# 🤠 Voice Clone Demo

This Space runs the **Voice Clone** Gradio demo (same UI flow as a VoxCPM-style TTS demo), branded for this repo.

## What it supports
- Voice design (text + control instruction)
- Voice cloning (reference audio)
- Ultimate cloning (reference audio + transcript)
- ASR auto-transcript for reference audio
- Adjustable CFG / steps / seed / denoise / normalize

## Important (model required)
This app needs a compatible VoiceClone/VoxCPM-style model.

Set one of these before running:
- `VOICECLONE_MODEL_ID` = Hugging Face repo id (e.g. a compatible model repo), or a local path
- or pass `--model-id /path/to/model` when running locally

### Run locally
```bash
pip install -e .
python app.py --model-id /path/to/model --port 7860
```

## Repo
Source project: https://github.com/CROGNIZANT/voice-clone
