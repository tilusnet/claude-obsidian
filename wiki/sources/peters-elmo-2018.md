---
type: source
address: c-000052
title: "Deep Contextualized Word Representations (ELMo)"
author: "Peters, Neumann, Iyyer, Gardner, Clark, Lee, Zettlemoyer"
date: 2018-06-01
url: https://arxiv.org/abs/1802.05365
source_type: academic_paper
venue: NAACL 2018
created: 2026-06-26
updated: 2026-06-26
tags:
  - source
  - elmo
  - contextual-embeddings
  - nlp
  - lstm
  - language-model
related:
  - "[[ELMo]]"
  - "[[LSTM]]"
  - "[[Embeddings]]"
  - "[[BERT]]"
status: ingested
---

# Deep Contextualized Word Representations — Peters et al. (2018)

Peters et al., NAACL 2018. arXiv:1802.05365. Introduced ELMo (Embeddings from Language Models): the first deep contextual word representation method to achieve large, consistent gains across a broad set of NLP benchmarks.

## Core Argument

Static embeddings (word2vec, GloVe) assign each word a single fixed vector regardless of context, making polysemy handling impossible. A model trained to predict surrounding words in context must learn context-sensitive representations by definition. ELMo extracts those internal states from a pre-trained bidirectional LSTM language model and makes them available to downstream task models as additional input features.

## Key Claims

- **Deep contextualization beats shallow**: using all internal biLM layers (not just the top) outperforms using only the top-layer output. Different layers encode different information (syntax vs. semantics).
- **Task-specific mixing**: learned scalar weights over layers allow each task to select the right mixture — NER prefers lower layers; WSD prefers higher layers.
- **Feature-based transfer**: freeze the biLM, concatenate ELMo vectors with word embeddings, train only the downstream head. This is cheaper and more compatible with existing NLP pipelines than full fine-tuning.
- **State-of-the-art on six benchmarks**: SQuAD (F1 +4.7), CoNLL NER (+3.5%), SRL, coref resolution, SNLI, SST sentiment analysis.

## Architecture

| Component | Details |
|-----------|---------|
| Token input | Character-level CNN producing 2048-dim char features, projected to 512-dim |
| biLM | 2-layer bidirectional LSTM; forward and backward LMs trained independently |
| Representations | 2L+1 = 5 vectors per token (raw embedding + 2 forward layers + 2 backward layers) |
| ELMo formula | ELMo_k = gamma * sum_j(softmax(s)_j * h_{k,j}) |
| Training corpus | 1 Billion Word Benchmark (~800M tokens) |

## How to Use ELMo

1. Pre-train (or download) the biLM on a large corpus.
2. Run inference to get per-token layer representations for your dataset.
3. Freeze biLM weights.
4. Add ELMo vectors as extra input features to any existing NLP model.
5. Learn task-specific scalar weights (s_j) and gamma jointly with the task model.
6. Optionally: also add ELMo at the output layer of the task model for further gains.

## Historical Position

| Before | ELMo | After |
|--------|------|-------|
| word2vec / GloVe: one vector per word, no context | Contextual biLSTM vectors, all layers, additive to existing models | BERT: deep bidirectional Transformer, full fine-tuning |

ELMo is the inflection point between the static-embedding era and the pre-trained LM era. It demonstrated that pre-trained contextual representations transfer broadly — the key insight that BERT and GPT then scaled with Transformers.

## Significance

- Best paper award candidate at NAACL 2018.
- Open-sourced via AllenNLP; widely adopted in 2018 NLP pipelines.
- The "task uses different layers" analysis directly influenced BERT's layer-probing literature.
- Introduced feature-based transfer as a viable alternative to fine-tuning for pre-trained LMs.

## Related Pages

[[ELMo]] | [[LSTM]] | [[Embeddings]] | [[BERT]] | [[Transformer Architecture]]
