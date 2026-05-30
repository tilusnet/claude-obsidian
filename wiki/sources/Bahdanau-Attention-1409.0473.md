---
address: c-000018
title: Neural Machine Translation by Jointly Learning to Align and Translate
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - arxiv
  - attention
  - nmt
  - year/2014
source_file: .raw/summaries/papers/bahdanau-attention-1409.0473.md
arxiv_id: "1409.0473"
---

# Neural Machine Translation by Jointly Learning to Align and Translate

**Authors:** [[Dzmitry Bahdanau]], Kyunghyun Cho, Yoshua Bengio · **Year:** 2014 · arXiv:1409.0473

## Core Contribution

Introduced the [[Attention Mechanism]] — allows the decoder to soft-search over the encoder's hidden states rather than compressing the full source into one fixed vector. The alignment between source and target words emerges automatically from training.

## Key Result

Competitive English-to-French BLEU scores; qualitative analysis shows learned alignments match human intuitions about word correspondence.

## Significance

Direct precursor to self-attention in [[Transformer Architecture]]. The fixed-length bottleneck it diagnoses is exactly what the Transformer eliminates entirely.

## Related

[[Attention Mechanism]] · [[Transformer Architecture]] · [[Dzmitry Bahdanau]] · [[BERT]] · [[GPT-2]]
