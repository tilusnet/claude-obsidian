---
address: c-000031
title: Dzmitry Bahdanau
type: entity
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - entity
  - researcher
  - attention
  - nmt
---

# Dzmitry Bahdanau

Researcher (with Kyunghyun Cho and Yoshua Bengio) who introduced the [[Attention Mechanism]] in the context of neural machine translation (2014).

## Key Paper

[[Bahdanau-Attention-1409.0473]] — "Neural Machine Translation by Jointly Learning to Align and Translate" (arXiv:1409.0473, ICLR 2015)

## Contribution

Diagnosed the fixed-length bottleneck in encoder-decoder NMT and proposed soft alignment (additive attention) as the fix. The alignment score function `FNN(tanh(W[q;k]))` is now called Bahdanau or additive attention.

## Significance

His attention mechanism is the direct ancestor of self-attention in [[Transformer Architecture]]. Without this paper, "Attention Is All You Need" would not exist.

## Related

[[Attention Mechanism]] · [[Transformer Architecture]] · [[Ashish Vaswani]]
