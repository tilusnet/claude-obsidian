---
title: GPT-1
address: c-000047
type: concept
aliases: ["Generative Pre-Training", "GPT-1 model"]
tags:
  - gpt
  - openai
  - unsupervised-pretraining
  - transformer
  - fine-tuning
created: 2026-05-29
---

# GPT-1

**GPT-1** (Generative Pre-Training, 2018) is [[OpenAI]]'s first large language model, introduced by [[Alec Radford]] in the blog post / paper "Improving Language Understanding by Generative Pre-Training."

It established the **two-stage recipe** that all subsequent GPT models follow:

1. **Unsupervised pre-training** on a large unlabelled text corpus using next-token prediction.
2. **Supervised fine-tuning** on small task-specific labelled datasets.

## Architecture

- 12-block Transformer decoder (117M parameters implied by later comparisons)
- Max context: 512 tokens
- Training corpus: ~5 GB of books text
- Compute: 0.96 petaflop-days (8× P600 GPUs × 30 days)

## Why It Matters

- First proof that a **single generic Transformer** can beat task-specific architectures across many NLP tasks.
- Achieved SOTA on 12/15 benchmarks at release, including large gains on commonsense reasoning (ROCStories +8.9%, COPA +7.4%).
- Introduced **zero-shot hints** — the same model can perform sentiment analysis without fine-tuning, foreshadowing [[GPT3-2005.14165]]'s few-shot learning.

## Lineage

```
Semi-supervised Sequence Learning (LSTM)
    ↓
ULMFiT (LSTM LM fine-tuning, Howard & Ruder)
    ↓
GPT-1 (Transformer + unsupervised pre-train + fine-tune)  ← here
    ↓
GPT-2 (scale + zero-shot, Radford 2019)
    ↓
GPT-3 (scale + few-shot, Brown et al. 2020)  → [[GPT3-2005.14165]]
    ↓
InstructGPT (RLHF fine-tuning, Ouyang et al. 2022)  → [[InstructGPT-2203.02155]]
```

## Relation to Contemporaries

- **[[BERT-1810.04805]]** (Oct 2018): bidirectional encoder vs GPT-1 decoder; BERT dominated fine-tuning benchmarks for ~2 years.
- **ELMo** (2018): context vectors, task-specific heads; less general than GPT-1.

## Connections

- [[Alec Radford]] — author
- [[OpenAI]] — organisation
- [[GPT1-Language-Unsupervised-2018]] — source
- [[Transformer Architecture]] — backbone
- [[Transfer Learning]] — paradigm
- [[Unsupervised Pre-training]] — core technique
- [[GPT3-2005.14165]] — successor
