---
address: c-000006
title: Transformer Architecture
created: 2026-05-29
tags:
  - concept
  - architecture
  - llm
type: concept
status: seed
updated: 2026-05-29
---

# Transformer Architecture

The dominant neural network architecture for language models, introduced in 2017. Replaced recurrent networks entirely with [[Attention Mechanism|self-attention]], enabling massive parallelism during training.

## Origin

**Paper**: "Attention Is All You Need" (Vaswani et al., 2017) — [[Google Brain]]
**Tagline**: Eliminate recurrence; replace with multi-head self-attention.

## Core Idea

Prior sequence models (RNNs, [[LSTM|LSTMs]]) processed tokens one-by-one, making them slow and prone to vanishing gradients. The Transformer processes the entire sequence in parallel using self-attention: each token attends to every other token simultaneously.

```
Input → [Positional Encoding] → [N × (Multi-Head Attention + FFN)] → Output
```

Key components:
- **Multi-head self-attention**: learns multiple attention patterns in parallel
- **Positional encoding**: injects sequence order (tokens have no inherent position)
- **Feed-forward sublayers**: per-token MLP applied after attention
- **Layer norm + residual connections**: enable deep stacking

## Why It Matters

Every major LLM is a Transformer:
- [[BERT]] (encoder-only)
- [[GPT-2]], [[GPT-3]] (decoder-only)
- [[T5]] (encoder-decoder)
- [[InstructGPT]] (decoder-only + [[RLHF]])

The architecture unlocked the scaling era: more compute → more parameters → more layers → better performance ([[Scaling Laws]]).

## Benchmark Results (Original Paper)

- WMT 2014 EN→DE: 28.4 BLEU (+2 over prior SOTA)
- WMT 2014 EN→FR: 41.8 BLEU (3.5 days, 8 GPUs)

## Variants Landscape (from [[Transformer-Family-V2-Weng]])

The original dense Transformer has evolved along three axes:
- **Context**: Transformer-XL (segment memory), Compressive Transformer (two-tier memory)
- **Efficiency**: Sparse Transformer (local+strided), Reformer (LSH O(L log L)), Linformer (linear)
- **Position**: Sinusoidal → Learned → Relative → RoPE → ALiBi

## Sources

[[Attention-Is-All-You-Need-1706.03762]] · [[Illustrated-Transformer-Alammar]] · [[Transformer-Family-V2-Weng]]

## Related

[[Attention Mechanism]] · [[BERT]] · [[GPT-2]] · [[GPT-3]] · [[T5]] · [[Scaling Laws]] · [[Google Brain]] · [[Ashish Vaswani]] · [[Jay Alammar]] · [[Lilian Weng]] · [[KV Cache]] · [[LSTM]]
