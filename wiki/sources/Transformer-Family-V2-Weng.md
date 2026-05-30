---
address: c-000030
title: "The Transformer Family Version 2.0"
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - web-article
  - transformer
  - survey
  - year/2023
source_file: .raw/summaries/articles/transformer-family-v2-weng-2023.md
source_url: https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/
---

# The Transformer Family Version 2.0

**Author:** [[Lilian Weng]] · Lil'Log, January 2023

## What It Covers

Comprehensive survey of Transformer variants post-2017. Organised around three axes: extending context, efficient attention, and adaptive computation. ~2× the length of the 2020 version.

## Key Variants Covered

**Positional Encoding Evolution:**
- Sinusoidal (original) → Learned → Relative → Rotary (RoPE) → ALiBi

**Efficient Attention:**
- Local / Sparse (Sparse Transformer, Longformer, Big Bird)
- LSH-based (Reformer) — O(L log L)
- Low-rank (Linformer, Performers) — O(L)

**Context Extension:**
- Transformer-XL: segment-level recurrence
- Compressive Transformer: two memory tiers
- Memorising Transformer: k-NN attention

**Adaptive Computation:**
- Adaptive Attention Span: per-head learned span
- Early exit (Depth-Adaptive, CALM)

## New Concepts for Wiki

- [[Rotary Position Embedding]] (RoPE): rotation-matrix positional encoding enabling length extrapolation
- Sparse attention patterns: local windows + global tokens
- ALiBi: linear bias enables inference beyond training length

## Related

[[Transformer Architecture]] · [[Attention Mechanism]] · [[Lilian Weng]] · [[Illustrated-Transformer-Alammar]]
