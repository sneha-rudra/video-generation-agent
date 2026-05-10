---
title: Video Generation Agent
colorFrom: indigo
colorTo: purple
sdk: gradio
sdk_version: 4.44.0
app_file: app.py
pinned: false
suggested_hardware: t4-medium
---

# Video Generation Agent

Turn an idea prompt into a short narrated video. A LangGraph agent writes a script, breaks it into scenes, generates a clip per scene with a local diffusion model, narrates each scene, and stitches the result into a final MP4.

All inference is local — no external LLM APIs.

## Pipeline

```
idea → script → scenes → enhanced visual prompts → clips (diffusion) → narration (TTS) → final MP4
```

Implemented as a LangGraph `StateGraph` with a SQLite checkpointer and per-scene retries.

## Models

| Stage     | Model                                  | Notes                          |
|-----------|----------------------------------------|--------------------------------|
| LLM       | `Qwen/Qwen2.5-3B-Instruct` (4-bit)     | Script + scene splitting       |
| Video     | `cerspense/zeroscope_v2_576w`          | Default; fits T4 fp16          |
| TTS       | `suno/bark-small`                      | Per-scene narration            |

The LLM is unloaded before the diffusion model is loaded so both fit on a single T4 (16GB).

## Hardware

T4 GPU (16GB) is the target. CPU is supported only for the smoke tests, which mock the heavy models.

## Required secrets

| Variable             | Required | Purpose                              |
|----------------------|----------|--------------------------------------|
| `LANGSMITH_API_KEY`  | yes      | Tracing every node run               |
| `LANGSMITH_PROJECT`  | yes      | LangSmith project name               |

The app fails fast at boot if these are missing. Set them as Space secrets in the Settings tab.

## Local development

```bash
pip install -r requirements.txt
cp .env.example .env   # fill in LangSmith keys
python app.py
```

## Evals

```bash
python -m evals.run_eval
```

Runs the canned dataset through the graph, sweeps `guidance_scale` × `num_inference_steps`, and writes a markdown report to `evals/reports/`. Uses `deepeval` G-Eval for script/scene quality and `torchmetrics` CLIPScore for prompt↔video alignment.

A CPU-only smoke test (diffusion and TTS mocked) runs on every push via GitHub Actions.

## Out of scope

LoRA finetuning, multi-character voice casting, lip-sync, music generation.
