---
address: c-000022
title: "Scaling Laws for Neural Language Models"
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - arxiv
  - scaling
  - year/2020
source_file: .raw/summaries/papers/scaling-laws-2001.08361.md
arxiv_id: "2001.08361"
---

# Scaling Laws for Neural Language Models

**Authors:** [[Jared Kaplan]], Sam McCandlish, Tom Henighan, Tom B. Brown, Benjamin Chess, Rewon Child, Scott Gray, Alec Radford, Jeffrey Wu, Dario Amodei · **Year:** 2020 · arXiv:2001.08361 · [[OpenAI]]

## Core Contribution

[[Scaling Laws]]: loss follows power laws over N (parameters), D (tokens), C (compute) spanning 7 orders of magnitude. Architecture details secondary to total parameter count.

## Key Equations

```
L(N) ∝ N^{-0.076}
L(D) ∝ D^{-0.095}
L(C) ∝ C^{-0.050}
```

## Revision

> [!contradiction] Revised by [[Chinchilla Scaling Laws]]
> This paper recommended maximising parameters. Hoffmann et al. (2022) showed tokens and parameters must scale equally — invalidating GPT-3's training strategy.

## Related

[[Scaling Laws]] · [[Chinchilla Scaling Laws]] · [[Jared Kaplan]] · [[OpenAI]] · [[GPT-3]]
