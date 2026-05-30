---
address: c-000044
title: KV Cache
full_name: Key-Value Cache
type: concept
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - concept
  - inference
  - optimisation
  - llm
---

# KV Cache

An inference optimisation for autoregressive Transformer models (decoder-only, e.g. [[GPT-2]], [[GPT-3]]). Previously computed key and value vectors are cached between generation steps to avoid redundant recomputation.

## Why It's Needed

In autoregressive generation, the model produces one token at a time. For each new token, attention requires Q/K/V vectors for all tokens in context. Without caching, every step recomputes K and V for all prior tokens — O(L²) total work.

With KV cache: K and V are computed once per token and stored. Each step only computes K/V for the new token. Total work drops to O(L).

## Memory Trade-off

KV cache trades compute for memory. Cache size scales as:
```
2 × num_layers × num_heads × head_dim × sequence_length × batch_size
```
For large models (GPT-3: 96 layers, 96 heads), the cache dominates GPU memory during long-context inference. This is why long-context inference is memory-bound, not compute-bound.

## Relation to Architecture

Only applies to **causal (decoder-only)** models. BERT-style encoders process the full sequence in parallel so caching is not applicable.

## Source

First described accessibly by [[Jay Alammar]] in [[Illustrated-GPT2-Alammar]].

## Related

[[GPT-2]] · [[GPT-3]] · [[Transformer Architecture]] · [[Attention Mechanism]] · [[Jay Alammar]]
