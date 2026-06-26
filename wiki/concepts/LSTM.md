---
type: concept
address: c-000051
title: "LSTM (Long Short-Term Memory)"
created: 2026-06-26
updated: 2026-06-26
tags:
  - concept
  - sequence-models
  - rnn
  - pre-transformer
status: developing
related:
  - "[[Transformer Architecture]]"
  - "[[Embeddings]]"
  - "[[BERT]]"
  - "[[GPT-1]]"
  - "[[GRU]]"
sources:
  - "[[olah-understanding-lstms-2015]]"
---

# LSTM (Long Short-Term Memory)

A recurrent neural network architecture designed to learn long-range dependencies in sequential data. Introduced by Hochreiter & Schmidhuber (1997). Dominant sequence model in NLP from ~2013 until [[Transformer Architecture]] took over in 2018-2019.

## The Problem LSTMs Solve

Standard RNNs process sequences one token at a time, passing a hidden state forward. In practice, gradients vanish during backpropagation through many steps, so the network forgets context from early in the sequence. LSTMs solve this with a separate **cell state** that acts as a long-term memory channel.

## Architecture

An LSTM cell has two state vectors at each time step:
- **Cell state** $C_t$ — long-term memory; modified additively by gates
- **Hidden state** $h_t$ — short-term output; fed to the next step and to downstream layers

### The Three Gates

All gates use sigmoid activations, producing values in (0, 1) that act as soft on/off switches.

**Forget gate** — decides what to erase from cell state:
$$f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f)$$

**Input gate** — decides what new information to write:
$$i_t = \sigma(W_i \cdot [h_{t-1}, x_t] + b_i)$$
$$\tilde{C}_t = \tanh(W_C \cdot [h_{t-1}, x_t] + b_C)$$

**Cell state update** — additive combination of forgetting and writing:
$$C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$$

**Output gate** — decides what to expose as the hidden state:
$$o_t = \sigma(W_o \cdot [h_{t-1}, x_t] + b_o)$$
$$h_t = o_t \odot \tanh(C_t)$$

### Why the Cell State Matters

The cell state update is **additive** (not multiplicative like a plain RNN). This means gradients flow back through time without being repeatedly multiplied by small weights, preserving long-range signal. Information persists in the cell state by default unless the forget gate actively erases it.

> [!key-insight] Conveyor belt intuition
> Olah's canonical framing: the cell state is a conveyor belt running through the chain. Gates selectively load or unload cargo. The belt itself runs unobstructed, preserving gradients.

## Variants

| Variant | Key change |
|---------|-----------|
| **Peephole connections** | Forget/input/output gates also see $C_{t-1}$ directly |
| **Coupled forget/input** | $f_t$ and $i_t$ are tied: what is forgotten is replaced by what is written |
| **GRU** | Merges cell and hidden state into one; two gates (reset + update); simpler but comparable performance |

## Historical Position

| Era | Dominant model |
|-----|---------------|
| Pre-2013 | Plain RNN (unusable for long sequences) |
| 2013-2018 | LSTM / BiLSTM (seq2seq, NMT, language modeling) |
| 2018+ | [[Transformer Architecture]] (parallel, scalable, better at long-range attention) |

Key LSTM-era milestones:
- **[[ELMo]] (2018)**: bidirectional LSTMs to produce contextual [[Embeddings]] — the first contextual word vectors, precursor to [[BERT]]
- **Semi-supervised Sequence Learning**: pre-train LSTM, fine-tune — a direct predecessor to [[GPT-1]]'s approach
- **ULMFiT**: LSTM language model fine-tuning (Howard & Ruder) — extended by [[GPT-1]] to Transformers

## Why Transformers Replaced LSTMs

1. **Sequential bottleneck**: LSTMs process one token at a time; Transformers process the full sequence in parallel, making them far faster on modern hardware.
2. **Long-range attention**: Self-attention has direct paths between any two positions; LSTMs degrade for very long sequences even with the cell state.
3. **Scale**: Transformers scale better with data and parameters.

See [[Transformer Architecture]] for the transition.

## Source

(Source: [[olah-understanding-lstms-2015]])
