---
address: c-000008
title: BERT
full_name: Bidirectional Encoder Representations from Transformers
created: 2026-05-29
updated: 2026-05-29
tags:
  - concept
  - model
  - llm
  - nlp
  - bert
  - pre-training
  - masked-lm
type: concept
status: full
---

# BERT

**Bidirectional Encoder Representations from Transformers** · [[Jacob Devlin]] · Google AI Language · October 2018 · [[BERT-1810.04805]]

## Core Insight

[[GPT-1]] (Radford 2018) reads text left-to-right: each token only sees prior context. BERT's central claim: **unidirectionality is the bottleneck**. By masking 15% of tokens and predicting them from *both* left and right context simultaneously, a single Transformer encoder achieves SOTA on 11 NLP tasks with minimal task-specific architecture.

## Pre-training Objectives

**1. Masked Language Model (MLM)**
- Randomly mask 15% of WordPiece tokens
- Of masked positions: 80% → `[MASK]`, 10% → random token, 10% → unchanged
- Predict the original token using bidirectional context
- The 80/10/10 split prevents a pre-train/fine-tune mismatch (no `[MASK]` at fine-tune time)

**2. Next Sentence Prediction (NSP)**
- Binary classification: is sentence B the actual next sentence after A?
- Uses the `[CLS]` token's final hidden state
- *Note: later ablations (RoBERTa, 2019) showed NSP hurts rather than helps — removing it improves performance.*

## Architecture

| Variant | Layers | Hidden | Heads | Params |
|---|---|---|---|---|
| BERT-BASE | 12 | 768 | 12 | 110M |
| BERT-LARGE | 24 | 1024 | 16 | 340M |

Encoder-only [[Transformer Architecture]] (bidirectional self-attention). BERT-BASE was sized to match GPT-1 for a direct comparison — same parameter count, different attention masking.

## Input Representation

Each token embedding = **token embedding + segment embedding + position embedding**

- `[CLS]` — prepended; final hidden state used for classification
- `[SEP]` — separates sentence pairs
- WordPiece tokenisation, 30k vocabulary

## Training Data

BooksCorpus (800M words) + English Wikipedia text (2,500M words) = ~3.3B words total.

## Key Results (at release)

- GLUE: **80.5** (+7.7pp absolute over prior SOTA)
- SQuAD v1.1 F1: **93.2** (+1.5pp, surpassing the top ensemble)
- SQuAD v2.0 F1: **83.1** (+8.7pp)
- SWAG: **86.3** (+8.3pp over GPT)

## Ablation: Why Bidirectionality Matters

The paper directly ablates GPT-style (LTR) training vs BERT-style (MLM):

| Config | MNLI-m | MRPC | SQuAD F1 |
|---|---|---|---|
| BERT (MLM + NSP) | 84.4 | 86.7 | 88.5 |
| GPT-style (LTR, no NSP) | 82.1 | 77.5 | 77.8 |

SQuAD collapses for left-to-right models because token-level predictions require right-side context (the question appears before the passage).

## Limitations

- **Encoder-only**: strong at understanding, not generation (no autoregressive decoding)
- **NSP**: later shown unnecessary (RoBERTa drops it)
- **Fine-tuning cost**: each task requires a separate fine-tuned checkpoint; [[GPT3-2005.14165]]'s [[In-Context Learning]] sidesteps this entirely
- **Masked vs causal**: MLM pre-training is not suited for open-ended generation; the GPT line eventually dominates for generative tasks

## Lineage

```
ELMo (2018) — context vectors, shallow bidirectional LSTMs
    ↓
BERT (2018) — deep bidirectional Transformer encoder  ← here
    ↓
RoBERTa (2019) — BERT without NSP, larger batch, more data
XLNet (2019) — permutation LM, overcomes MLM mismatch
T5 (2019)    — encoder-decoder, text-to-text  → [[T5-1910.10683]]
    ↓
(GPT-3 ICL largely displaces fine-tuning for generalist use)
```

## Connections

- [[Jacob Devlin]] — lead author
- [[Google Brain]] — organisation
- [[BERT-1810.04805]] — source page (full paper details)
- [[GPT1-Language-Unsupervised-2018]] — the paper BERT directly responds to
- [[GPT-1]] — unidirectional predecessor
- [[Transformer Architecture]] — backbone
- [[Unsupervised Pre-training]] — core technique
- [[Transfer Learning]] — paradigm
- [[GPT3-2005.14165]] — successor that partially displaces fine-tuning
