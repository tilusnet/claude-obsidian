---
address: c-000049
title: Embeddings
created: 2026-05-31
updated: 2026-05-31
tags:
  - concept
  - embeddings
  - representations
  - nlp
type: concept
status: seed
related:
  - "[[BERT]]"
  - "[[Transformer Architecture]]"
  - "[[Attention Mechanism]]"
  - "[[Transfer Learning]]"
---

# Embeddings

A dense vector representation of a token, word, sentence, or document in a continuous high-dimensional space. Embeddings are the bridge between discrete symbolic text and the continuous mathematics of neural networks.

## Two Eras

**Static embeddings** (pre-2018): one fixed vector per word regardless of context. word2vec, GloVe, fastText. The word "bank" has the same vector whether it means a riverbank or a financial institution.

**Contextual embeddings** (2018+): each token gets a different vector depending on its surrounding context. [[ELMo]] introduced this with bidirectional [[LSTM|LSTMs]]; [[BERT]] perfected it with deep bidirectional Transformer encoders.

## Input Embeddings (BERT)

Each token's input representation is the **sum of three embeddings** (Source: [[BERT]]):

| Component | Purpose |
|---|---|
| Token embedding | Which word/subword (WordPiece, 30k vocab) |
| Segment embedding | Which sentence in a pair (A or B) |
| Position embedding | Where in the sequence (learned, not sinusoidal) |

Special tokens: `[CLS]` prepended to every input; `[SEP]` separates sentence pairs.

## Output Embeddings

After passing through all Transformer layers, each token has a **contextual hidden state** — a rich embedding encoding its meaning in this specific context. These are the representations used for downstream tasks.

The `[CLS]` token's final hidden state serves as a pooled **sentence embedding** for classification tasks in BERT's fine-tuning paradigm.

## Position Embeddings

The Transformer has no inherent notion of sequence order — self-attention is permutation-invariant. Position embeddings inject order information (Source: [[Transformer Architecture]]):

- **Sinusoidal** (original "Attention Is All You Need"): fixed, deterministic
- **Learned** (BERT, GPT): trained alongside the model
- **Relative** → **RoPE** → **ALiBi**: later evolutions enabling longer context

## Gaps in This Wiki

- word2vec / GloVe / fastText lineage not yet ingested
- [[ELMo]] (shallow bidirectional [[LSTM]] predecessor to BERT) — now ingested; see [[ELMo]] concept page
- Sentence embeddings / dense retrieval (used in the wiki-retrieve pipeline) not yet ingested
- Embedding fine-tuning vs. frozen embeddings trade-offs not covered

## Sources

[[BERT-1810.04805]] · [[Attention-Is-All-You-Need-1706.03762]] · [[Illustrated-Transformer-Alammar]]

## Related

[[BERT]] · [[Transformer Architecture]] · [[Attention Mechanism]] · [[Transfer Learning]] · [[Unsupervised-Pre-training]] · [[KV Cache]]
