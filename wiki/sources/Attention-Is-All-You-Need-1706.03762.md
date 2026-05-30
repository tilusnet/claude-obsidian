---
address: c-000019
title: "Attention Is All You Need"
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - arxiv
  - transformer
  - architecture
  - year/2017
source_file: .raw/summaries/papers/attention-is-all-you-need-1706.03762.md
arxiv_id: "1706.03762"
---

# Attention Is All You Need

**Authors:** [[Ashish Vaswani]], Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, Illia Polosukhin · **Year:** 2017 · arXiv:1706.03762 · [[Google Brain]]

## Core Contribution

Introduced the [[Transformer Architecture]]: a sequence model built entirely on multi-head self-attention, eliminating recurrence and convolutions. Enabled full parallelism during training.

## Key Results

- 28.4 BLEU on WMT 2014 EN→DE (+2 over prior SOTA)
- 41.8 BLEU on EN→FR (3.5 days on 8 GPUs)
- Generalised to English constituency parsing

## Significance

The most cited paper in the LLM era. Every subsequent architecture — [[BERT]], [[GPT-2]], [[GPT-3]], [[T5]], [[InstructGPT]] — is a Transformer variant.

## Related

[[Transformer Architecture]] · [[Attention Mechanism]] · [[Ashish Vaswani]] · [[Google Brain]]
