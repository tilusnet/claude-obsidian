---
address: c-000013
title: Scaling Laws
created: 2026-05-29
tags:
  - concept
  - scaling
  - llm
  - openai
type: concept
status: seed
updated: 2026-05-29
---

# Scaling Laws

(Kaplan et al., [[OpenAI]], 2020). Empirical finding that LLM performance follows **predictable power laws** over model parameters (N), training compute (C), and dataset size (D).

## Paper

"Scaling Laws for Neural Language Models" — Kaplan et al., 2020

## Core Findings

1. **Loss follows power laws**: `L(N) ∝ N^{-0.076}`, `L(D) ∝ D^{-0.095}`, `L(C) ∝ C^{-0.050}`
2. **Smooth, predictable improvement**: no phase transitions, no plateaus — just smooth improvement with scale
3. **Parameters dominate**: given a fixed compute budget, it's better to train a larger model for fewer steps than a smaller model to convergence
4. **Data rarely the bottleneck**: dataset size can usually be scaled proportionally to model size

## Practical Implication

If you know your compute budget, you can predict the best model size and training duration before training starts. This enabled systematic scaling of GPT-3 and later models.

> [!contradiction] Revised by [[Chinchilla Scaling Laws]]
> Kaplan et al. recommended prioritising parameters over training tokens. Hoffmann et al. (2022) showed this was wrong — tokens and parameters should be scaled equally. GPT-3 was under-trained.

## Source

[[Scaling-Laws-2001.08361]]

## Related

[[Chinchilla Scaling Laws]] · [[GPT-3]] · [[Emergent Abilities]] · [[OpenAI]] · [[DeepMind]] · [[Jared Kaplan]]
