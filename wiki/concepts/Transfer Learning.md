---
address: c-000043
title: Transfer Learning
type: concept
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - concept
  - training
  - nlp
  - llm
---

# Transfer Learning

The practice of pre-training a model on a large general-purpose dataset, then adapting it to downstream tasks — either via fine-tuning or [[In-Context Learning]]. The dominant training paradigm for NLP since 2018.

## Two Phases

1. **Pre-training**: train on large unlabelled corpus; learn general representations (next-token prediction, masked LM, text-to-text)
2. **Adaptation**: either fine-tune on task-specific data, or use [[In-Context Learning]] (no gradient updates)

## Evolution in This Vault

| Year | Model | Adaptation method |
|---|---|---|
| 2018 | [[GPT-1]] | Fine-tune on task data (same Transformer, no arch changes) |
| 2018 | [[BERT-1810.04805\|BERT]] | Fine-tune with task head |
| 2019 | [[T5-1910.10683\|T5]] | Fine-tune text-to-text |
| 2020 | [[GPT3-2005.14165\|GPT-3]] | [[In-Context Learning]] (no fine-tuning) |
| 2022 | [[InstructGPT-2203.02155\|InstructGPT]] | [[RLHF]] fine-tuning |

## Key Insight from T5

[[Colin Raffel]] showed that unifying all tasks as text-to-text makes transfer learning more systematic — the model learns a general "task-following" capability rather than task-specific representations.

## Related

[[BERT]] · [[T5]] · [[GPT-3]] · [[In-Context Learning]] · [[RLHF]] · [[Jacob Devlin]] · [[Colin Raffel]]
