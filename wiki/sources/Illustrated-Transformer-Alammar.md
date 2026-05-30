---
address: c-000027
title: "The Illustrated Transformer"
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - web-article
  - transformer
  - explainer
source_file: .raw/summaries/articles/illustrated-transformer-alammar-2018.md
source_url: https://jalammar.github.io/illustrated-transformer/
---

# The Illustrated Transformer

**Author:** [[Jay Alammar]] · jalammar.github.io

## What It Covers

Visual walkthrough of [[Transformer Architecture]]: encoder/decoder stacks, self-attention Q/K/V mechanics, multi-head attention, positional encoding, residual connections, layer norm, and beam search decoding.

## Notable Additions to Wiki

- **Step-by-step Q/K/V intuition**: Query = "what am I looking for?", Key = "what do I contain?", Value = "what do I return?"
- **Matrix formulation**: `Attention(Q,K,V) = softmax(QKᵀ/√d_k)·V` derived visually
- **8-head attention**: each head learns different relationship types in parallel
- **Sinusoidal positional encoding**: sin/cos at different frequencies enable extrapolation

## Significance

Featured at Stanford, Harvard, MIT, Princeton, CMU. Most widely cited visual explanation of the Transformer. Updated 2025 with animations course.

## Related

[[Transformer Architecture]] · [[Attention Mechanism]] · [[Jay Alammar]] · [[Attention-Is-All-You-Need-1706.03762]]
