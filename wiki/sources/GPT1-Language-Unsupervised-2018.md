---
title: "Improving language understanding with unsupervised learning"
address: c-000045
type: source
author: "[[Alec Radford]]"
org: "[[OpenAI]]"
date: 2018-06-11
url: https://openai.com/index/language-unsupervised/
paper: "Improving Language Understanding by Generative Pre-Training"
tags:
  - gpt1
  - unsupervised-pretraining
  - transformer
  - transfer-learning
  - fine-tuning
created: 2026-05-29
---

# GPT-1: Improving language understanding with unsupervised learning

> [!key-insight] The GPT-1 announcement
> First demonstration that a Transformer trained via unsupervised language modelling, then fine-tuned on small supervised datasets, can achieve SOTA across **12 of 15** diverse NLP benchmarks with a single model and minimal hyperparameter tuning.

**Date:** June 11, 2018
**Author:** [[Alec Radford]] ([[OpenAI]])
**URL:** https://openai.com/index/language-unsupervised/

## Core Idea

Two-stage recipe:
1. **Unsupervised pre-training** — train a Transformer on a large unlabelled corpus using language modelling (predict next token) as the training signal.
2. **Supervised fine-tuning** — adapt the same model to specific downstream tasks with small labelled datasets.

The same core model, with no task-specific architecture changes, achieves strong results across textual entailment, semantic similarity, reading comprehension, commonsense reasoning, sentiment analysis, and linguistic acceptability.

## Architecture

| Property | Value |
|---|---|
| Architecture | 12-block (37-layer) Transformer decoder |
| Max sequence length | 512 tokens |
| Training data | ~5 GB of books (~thousands of books) |
| Training compute | 1 month × 8× P600 GPUs = **0.96 petaflop-days** |
| Ensembling | None — single forward LM |

Follows the same [[Transformer Architecture]] introduced in [[Attention-Is-All-You-Need-1706.03762]], decoder-only variant.

## Benchmarks

SOTA on **12 of 15** tasks at release:

| Dataset | Task | SOTA | GPT-1 |
|---|---|---|---|
| ROCStories | Commonsense reasoning | 77.6 | **86.5** (+8.9) |
| COPA | Commonsense reasoning | 71.2 | **78.6** (+7.4) |
| SciTail | Textual entailment | 83.3 | **88.3** (+5.0) |
| QNLI | Textual entailment | 82.3 | **88.1** (+5.8) |
| CoLA | Linguistic acceptability | 35.0 | **45.4** (+10.4) |
| GLUE | Multi-task | 68.9 | **72.8** (+3.9) |
| RACE | Reading comprehension | 53.3 | **59.0** (+5.7) |

Strongest gains on tasks requiring **multi-sentence reasoning** and **world knowledge** — attributed to unsupervised learning.

## Prior Work Lineage

- Builds on **Semi-supervised Sequence Learning** (pre-train LSTM, fine-tune)
- Extends **ULMFiT** (LSTM language model fine-tuning) to Transformer + broader task types
- Similar to but more task-agnostic than **ELMo** (context vectors, task-specific heads)

## Zero-Shot Seed

The language model can hint at task performance without any fine-tuning — e.g., sentiment analysis by predicting "positive" / "negative" after "very" (~80% SST accuracy). This is the embryo of [[GPT-2]]'s zero-shot framing and [[GPT3-2005.14165]]'s few-shot approach.

## Drawbacks

- **Compute cost:** 1 month on 8 GPUs for pre-training (one-time; model released)
- **Text-only world model:** internet text is incomplete and biased
- **Brittle generalisation:** adversarial / out-of-distribution failures persist

## Connections

- [[Alec Radford]] — sole named author; also leads [[GPT-2]] (2019)
- [[OpenAI]] — organisation
- [[Transformer Architecture]] — backbone
- [[Transfer Learning]] — central concept
- [[Unsupervised Pre-training]] — central concept
- [[GPT3-2005.14165]] — direct successor; scales this recipe massively
- [[BERT-1810.04805]] — contemporaneous (BERT released Oct 2018); **directly critiques GPT-1's unidirectionality**; ablation shows LTR (GPT-style) SQuAD F1 of 77.8 vs BERT's 88.5
