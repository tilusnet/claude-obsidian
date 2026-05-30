---
address: c-000007
title: Attention Mechanism
created: 2026-05-29
tags:
  - concept
  - architecture
  - llm
type: concept
status: seed
updated: 2026-05-29
---

# Attention Mechanism

A mechanism that allows a neural network to selectively focus on relevant parts of the input when producing each output token. The foundation of the [[Transformer Architecture]].

## Origins

**Bahdanau Attention (2014)**: "Neural Machine Translation by Jointly Learning to Align and Translate" (Bahdanau et al.)
- First practical attention mechanism, applied to RNN-based neural machine translation
- Enabled models to focus on specific source words regardless of their distance in the sequence
- Broke the bottleneck of compressing entire source sentences into a single fixed-size vector

**Self-Attention (2017)**: Generalised in "Attention Is All You Need" ([[Google Brain]])
- Each token attends to every other token in the same sequence (not just encoder→decoder)
- Multi-head variant runs several attention operations in parallel, learning different relationship types

## Mechanics

```
Attention(Q, K, V) = softmax(QKᵀ / √d_k) · V
```

- **Query (Q)**: "what am I looking for?"
- **Key (K)**: "what do I contain?"
- **Value (V)**: "what do I return if selected?"
- **√d_k** scaling: prevents dot products from becoming too large in high dimensions

## Variants

- **Self-attention**: Q, K, V all from the same sequence
- **Cross-attention**: Q from decoder, K/V from encoder (used in T5, Bahdanau NMT)
- **Multi-head attention**: H parallel attention heads concatenated and projected
- **Causal/masked self-attention**: future tokens masked — used in GPT-family decoders

## Significance

The key insight of attention: representation quality scales with context window rather than being bottlenecked by sequence position. This directly enabled [[Scaling Laws]] to work — more parameters + larger context = better models.

## Attention Family (Weng Taxonomy)

| Type | Score function | Paper |
|---|---|---|
| Additive (Bahdanau) | FNN(tanh(W[q;k])) | [[Bahdanau-Attention-1409.0473]] |
| Dot-Product | q · k | [[Attention-Is-All-You-Need-1706.03762]] |
| Scaled Dot-Product | q · k / √n | [[Attention-Is-All-You-Need-1706.03762]] |

Soft vs hard: soft attention (weighted sum, differentiable) vs hard (single selection, non-differentiable). Modern LLMs use soft.

## Sources

[[Bahdanau-Attention-1409.0473]] · [[Attention-Is-All-You-Need-1706.03762]] · [[Attention-Attention-Weng]] · [[Illustrated-Transformer-Alammar]]

## Related

[[Transformer Architecture]] · [[BERT]] · [[GPT-2]] · [[GPT-3]] · [[T5]] · [[Dzmitry Bahdanau]] · [[Ashish Vaswani]] · [[Lilian Weng]] · [[Jay Alammar]]
