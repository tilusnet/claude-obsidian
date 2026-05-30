---
address: c-000014
title: Chinchilla Scaling Laws
created: 2026-05-29
tags:
  - concept
  - scaling
  - llm
  - deepmind
type: concept
status: seed
updated: 2026-05-29
---

# Chinchilla Scaling Laws

(Hoffmann et al., [[DeepMind]], 2022). Revised the [[Scaling Laws]] of Kaplan et al. by showing that **tokens and parameters must be scaled equally** for compute-optimal training. Prior models, including [[GPT-3]], were severely under-trained.

## Paper

"Training Compute-Optimal Large Language Models" — Hoffmann et al., 2022

## Core Finding

The compute-optimal ratio is approximately **20 training tokens per model parameter**:

```
Optimal tokens ≈ 20 × N_parameters
```

Tested empirically by training hundreds of models. The 70B-parameter "Chinchilla" model, trained on 1.4T tokens, outperformed [[GPT-3]] (175B) on most benchmarks despite being 2.5× smaller.

## What This Overturned

Kaplan et al. [[Scaling Laws]] had suggested prioritising parameters over data. Chinchilla showed:

| Model | Parameters | Training Tokens | Status |
|---|---|---|---|
| GPT-3 | 175B | ~300B | Under-trained |
| Chinchilla | 70B | 1.4T | Compute-optimal |
| Gopher | 280B | ~300B | Under-trained |

> [!contradiction] Contradicts [[Scaling Laws]]
> Kaplan scaling laws recommended maximising parameters given compute. Chinchilla shows tokens should scale proportionally with parameters — both are equally important.

## Industry Impact

- Shifted post-2022 LLM training toward smaller, more data-efficient models
- Motivated LLaMA, Mistral, and similar "over-trained" efficient models
- Challenged the "just scale parameters" mindset that dominated 2020–2021

## Post-Chinchilla Inference Insight

Subsequent work (LLaMA, Mistral) pushed further: training *beyond* Chinchilla-optimal on cheap compute to produce a smaller model that is cheaper at *inference* time. Chinchilla optimises training efficiency; inference efficiency is a separate objective.

## Source

[[Chinchilla-2203.15556]]

## Related

[[Scaling Laws]] · [[GPT-3]] · [[Emergent Abilities]] · [[DeepMind]] · [[OpenAI]] · [[Jordan Hoffmann]] · [[Jared Kaplan]]
