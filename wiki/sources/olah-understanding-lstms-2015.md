---
type: source
address: c-000050
title: "Understanding LSTM Networks"
author: Christopher Olah
date: 2015-08-27
url: https://colah.github.io/posts/2015-08-Understanding-LSTMs/
source_type: blog_post
created: 2026-06-26
updated: 2026-06-26
tags:
  - source
  - lstm
  - rnn
  - sequence-models
related:
  - "[[LSTM]]"
  - "[[Transformer Architecture]]"
  - "[[Embeddings]]"
  - "[[BERT]]"
  - "[[GRU]]"
status: ingested
---

# Understanding LSTM Networks — Olah (2015)

Canonical blog post introducing LSTMs to a broad audience. Widely cited as the clearest intuitive explanation of the LSTM architecture. Published at colah.github.io.

## Core Argument

Standard RNNs fail at long-term dependencies because gradients vanish during backpropagation through many time steps. LSTMs solve this with an explicit **cell state** — a conveyor belt of information — controlled by multiplicative gates that decide what to keep, add, or output at each step.

## Key Claims

- The **cell state** is the key innovation: information flows through it with minimal transformation unless gates intervene.
- **Forget gate** (sigmoid): decides what fraction of each cell state dimension to erase. Near-0 = forget, near-1 = keep.
- **Input gate** (sigmoid + tanh): decides what new information to write into the cell state.
- **Output gate** (sigmoid + tanh): decides what part of the cell state to expose as the hidden state.
- Gates preserve gradients through time because the cell state update is additive (not multiplicative like a plain RNN), avoiding the vanishing gradient problem.

## Variants Covered

| Variant | Change |
|---------|--------|
| Peephole connections | Gates also see cell state directly |
| Coupled forget/input | One gate handles both forget and input |
| GRU | Merges cell+hidden state; two gates instead of three |

## Relationship to Other Architectures

- LSTMs are the dominant pre-Transformer sequence model. [[Transformer Architecture]] replaced them for most NLP tasks by 2018-2019.
- [[BERT]] ablations show BiLSTM + LTR underperforms deep bidirectional attention.
- [[Embeddings]]: ELMo used bidirectional LSTMs to produce the first contextual word embeddings, preceding [[BERT]].
- [[GPT-1]] explicitly positions itself against LSTM-based Semi-supervised Sequence Learning.

## Significance

This post is the primary reason the LSTM mental model (cell state as conveyor belt, three gates) became canonical in the field. Olah's diagrams are reproduced in most deep learning courses.
