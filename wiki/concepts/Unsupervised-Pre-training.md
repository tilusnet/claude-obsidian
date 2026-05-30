---
title: Unsupervised Pre-training
address: c-000048
type: concept
aliases: ["unsupervised pretraining", "generative pre-training", "language model pre-training"]
tags:
  - pre-training
  - unsupervised-learning
  - transfer-learning
  - language-models
created: 2026-05-29
---

# Unsupervised Pre-training

**Unsupervised pre-training** is the practice of training a model on a large unlabelled corpus using a self-supervised objective (typically next-token prediction), then adapting the learned representations to downstream tasks.

It is the central technique that makes modern large language models possible.

## Why Unsupervised?

- Removes the bottleneck of human labelling — scales with cheap raw text.
- Internet-scale corpora (terabytes) dwarf any labelled dataset.
- Learned representations encode syntax, semantics, world knowledge, and reasoning patterns implicitly.

## Historical Progression

| Year | Model | Technique | Signal |
|---|---|---|---|
| 2013 | word2vec, GloVe | Word vector training | Local co-occurrence |
| 2015 | Skip-Thought Vectors | Sentence-level pre-training | Predict adjacent sentences |
| 2018 | **[[GPT-1]]** | Transformer LM pre-train + fine-tune | Next-token prediction |
| 2018 | **[[BERT-1810.04805]]** | Transformer masked LM pre-train + fine-tune | Masked token prediction |
| 2019 | GPT-2 | Same as GPT-1, larger scale | Next-token prediction |
| 2020 | **[[GPT3-2005.14165]]** | Same, no fine-tuning; few-shot prompting | Next-token prediction |
| 2020 | **[[T5-1910.10683]]** | Text-to-text pre-training | Span denoising |

## Two Dominant Pre-training Objectives

1. **Causal LM (CLM)** — predict the next token given all previous tokens. Used by GPT series. Good for generation.
2. **Masked LM (MLM)** — predict randomly masked tokens given context from both directions. Used by BERT. Good for understanding.

## Relationship to Transfer Learning

Unsupervised pre-training is the first stage of [[Transfer Learning]]. The pre-trained model's weights encode general knowledge; fine-tuning or prompting transfers them to specific tasks.

## Key Insight from GPT-1

Even on tasks thought to require world knowledge (commonsense reasoning, reading comprehension), the model gains most of its capability during unsupervised pre-training, not fine-tuning. Fine-tuning provides task formatting, not the underlying capability.

## Connections

- [[GPT-1]] — introduced Transformer-based unsupervised pre-training
- [[BERT-1810.04805]] — masked variant; contemporaneous with GPT-1
- [[GPT3-2005.14165]] — removes fine-tuning; emergent few-shot capability at scale
- [[Scaling Laws-2001.08361]] — quantifies how pre-training performance scales with compute/data/params
- [[Transfer Learning]] — the broader paradigm
- [[Alec Radford]] — GPT-1 author
