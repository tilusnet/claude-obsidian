---
address: c-000029
title: "Attention? Attention!"
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - web-article
  - attention
  - explainer
  - year/2018
source_file: .raw/summaries/articles/attention-attention-weng-2018.md
source_url: https://lilianweng.github.io/posts/2018-06-24-attention/
---

# Attention? Attention!

**Author:** [[Lilian Weng]] · Lil'Log, June 2018

## What It Covers

Comprehensive taxonomy of attention mechanisms from Bahdanau (2014) through the Transformer. Covers soft vs hard attention, global vs local attention, self-attention, Neural Turing Machines, Pointer Networks, and Self-Attention GAN.

## Attention Family Taxonomy

| Type | Score function |
|---|---|
| Content-based | cosine(q, k) |
| Additive (Bahdanau) | FNN(tanh(W[q;k])) |
| Dot-Product | q · k |
| Scaled Dot-Product | q · k / √n |

## Notable Additions to Wiki

- Full mathematical derivation of Bahdanau alignment: `c_t = Σ α_{t,i} · h_i`
- Soft vs hard attention trade-offs (differentiability vs speed)
- NTM memory addressing: content-based + location-based combined
- Pointer Networks as attention-for-index-selection

## Related

[[Attention Mechanism]] · [[Transformer Architecture]] · [[Lilian Weng]] · [[Bahdanau-Attention-1409.0473]]
