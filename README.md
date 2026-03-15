# autoresonance

Autonomous experiment loop for music & audio research.

## What

An agent-driven research system that **designs, runs, and iterates on audio ML experiments autonomously** — combining LLM-guided experiment design (autoresearch pattern) with systematic hyperparameter optimization (Optuna).

## Research Targets

- **Genre Classification** — multi-label genre tagging from audio
- **Mood Tagging** — emotional/atmospheric labeling (energetic, melancholic, chill, ...)
- **Quality Prediction** — "why does this track resonate?" — subjective rating prediction

## Architecture

```
┌─────────────────────────────────────────┐
│  autoresearch layer (LLM)               │
│  - reads experiment logs                │
│  - designs next experiment              │
│  - modifies code/features/model arch    │
│  - decides structural changes           │
├─────────────────────────────────────────┤
│  optuna layer (numerical optimization)  │
│  - tunes hyperparameters within a       │
│    given experiment design              │
│  - pruning, bayesian search             │
├─────────────────────────────────────────┤
│  experiment runner                      │
│  - feature extraction (mel, MFCC,       │
│    chroma, CLAP, wav2vec, ...)          │
│  - model training & evaluation          │
│  - metric logging                       │
└─────────────────────────────────────────┘
```

## Datasets

- [MTG-Jamendo](https://mtg.github.io/mtg-jamendo-dataset/) — 55K tracks, mood + genre tags, CC licensed
- [FMA](https://github.com/mdeff/fma) — 106K tracks, rich metadata
- [MusicCaps](https://huggingface.co/datasets/google/MusicCaps) — 5.5K tracks with text captions

## Inspiration

- [autoresearch](https://github.com/karpathy/autoresearch) — Karpathy's autonomous research pattern
- [autoresearch-rl](https://github.com/vivekvkashyap/autoresearch-rl) — RL post-training variant (60+ autonomous experiments, eval 0.475→0.550)

## Status

🌱 Early stage — architecture design
