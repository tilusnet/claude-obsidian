---
address: c-000033
title: Jacob Devlin
type: entity
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - entity
  - researcher
  - bert
  - google
---

# Jacob Devlin

Lead author of BERT (2018), the paper that established bidirectional pre-training as the dominant NLU paradigm. Worked at Google.

## Key Paper

[[BERT-1810.04805]] — "BERT: Pre-training of Deep Bidirectional Transformers" (arXiv:1810.04805, 2018)

## Contribution

Introduced masked language modelling and next sentence prediction as pre-training objectives for encoder-only Transformers. Established the pre-train → fine-tune paradigm.

## Architectural Context

BERT was a direct response to [[GPT-1]] (Radford, 2018). The BERT paper explicitly benchmarks a GPT-style LTR-only model against BERT and shows bidirectionality is decisive, especially for token-level tasks like QA: LTR SQuAD F1 drops to 77.8 vs BERT's 88.5.

## Co-authors

Ming-Wei Chang, Kenton Lee, Kristina Toutanova (all Google AI Language)

## Related

[[BERT]] · [[BERT-1810.04805]] · [[Transfer Learning]] · [[Google Brain]] · [[Ashish Vaswani]] · [[GPT-1]] · [[GPT1-Language-Unsupervised-2018]]
