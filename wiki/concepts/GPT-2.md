---
address: c-000009
title: GPT-2
full_name: Generative Pre-trained Transformer 2
created: 2026-05-29
tags:
  - concept
  - model
  - llm
  - openai
type: concept
status: seed
updated: 2026-05-29
---

# GPT-2

**Generative Pre-trained Transformer 2** (Radford et al., [[OpenAI]], 2019). Demonstrated that scaling a decoder-only [[Transformer Architecture]] on diverse internet text produces a model capable of performing diverse NLP tasks without any task-specific fine-tuning.

## Paper

"Language Models are Unsupervised Multitask Learners" — Radford et al., 2019

## Core Contribution

GPT-2 showed that a language model trained purely on next-token prediction could perform translation, summarisation, and question-answering **zero-shot** — without being explicitly trained for these tasks. The key insight: task descriptions naturally appear in web text, so the model implicitly learns task switching.

## Architecture

- Decoder-only [[Transformer Architecture]] (causal self-attention)
- Largest version: 1.5B parameters (controversial "too dangerous to release" announcement)
- Trained on WebText: 8M web pages (~40GB)

## Scale vs GPT-1

| | GPT-1 | GPT-2 |
|---|---|---|
| Parameters | 117M | 1.5B |
| Training data | BookCorpus | WebText |
| Capability | Transfer learning | Multitask zero-shot |

## Significance

GPT-2 was the first hint that scale alone could substitute for task-specific training. [[GPT-3]] pushed this much further, introducing formal [[In-Context Learning]].

## Related

[[GPT-3]] · [[Transformer Architecture]] · [[In-Context Learning]] · [[Scaling Laws]] · [[OpenAI]] · [[BERT]]
