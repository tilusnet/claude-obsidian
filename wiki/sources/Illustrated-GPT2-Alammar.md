---
address: c-000028
title: "The Illustrated GPT-2"
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - web-article
  - gpt2
  - explainer
source_file: .raw/summaries/articles/illustrated-gpt2-alammar-2019.md
source_url: https://jalammar.github.io/illustrated-gpt2/
---

# The Illustrated GPT-2

**Author:** [[Jay Alammar]] · jalammar.github.io

## What It Covers

Visual deep-dive into decoder-only [[Transformer Architecture]] as used in [[GPT-2]]. Covers masked self-attention, [[KV Cache]], multi-head attention internals, and contrast with [[BERT]].

## Notable Additions to Wiki

- **Masked self-attention**: future tokens blocked — causal structure for generation
- **[[KV Cache]]**: during inference, key/value vectors are cached per token to avoid recomputation — critical inference optimisation first described here accessibly
- **GPT-2 vs BERT table**: auto-regressive vs bidirectional; generation vs understanding
- **Music Transformer**: demonstrates Transformer applied to musical sequences

## Related

[[GPT-2]] · [[KV Cache]] · [[Transformer Architecture]] · [[BERT]] · [[Jay Alammar]]
