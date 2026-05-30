---
address: c-000025
title: "Training Compute-Optimal Large Language Models (Chinchilla)"
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - arxiv
  - chinchilla
  - scaling
  - year/2022
source_file: .raw/summaries/papers/chinchilla-2203.15556.md
arxiv_id: "2203.15556"
---

# Training Compute-Optimal Large Language Models (Chinchilla)

**Authors:** [[Jordan Hoffmann]], Sebastian Borgeaud, et al. (22 authors) · **Year:** 2022 · arXiv:2203.15556 · [[DeepMind]]

## Core Contribution

[[Chinchilla Scaling Laws]]: trained 400+ models to show parameters and tokens must scale **equally**. Optimal ratio: ~20 tokens per parameter.

## Result

Chinchilla (70B, 1.4T tokens): 67.5% MMLU, outperforming Gopher (280B) and [[GPT-3]] (175B) at equivalent compute.

## Contradiction with Kaplan

> [!contradiction] Overturns [[Scaling Laws]]
> Kaplan et al. said prioritise parameters. This paper proves tokens matter equally. GPT-3 was severely under-trained.

## Industry Impact

Shifted post-2022 training toward smaller, data-rich models (LLaMA, Mistral). The "over-train for inference efficiency" insight (train well past Chinchilla-optimal) followed from this work.

## Related

[[Chinchilla Scaling Laws]] · [[Scaling Laws]] · [[Jordan Hoffmann]] · [[DeepMind]] · [[GPT-3]]
