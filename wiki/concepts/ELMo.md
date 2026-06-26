---
type: concept
address: c-000053
title: "ELMo (Embeddings from Language Models)"
created: 2026-06-26
updated: 2026-06-26
tags:
  - concept
  - contextual-embeddings
  - nlp
  - lstm
  - language-model
  - pre-transformer
status: developing
related:
  - "[[LSTM]]"
  - "[[Embeddings]]"
  - "[[BERT]]"
  - "[[Transformer Architecture]]"
sources:
  - "[[peters-elmo-2018]]"
---

# ELMo (Embeddings from Language Models)

A deep contextualized word representation method introduced by Peters et al. at NAACL 2018 (arXiv:1802.05365). ELMo is the first method to show that pre-trained contextual representations transfer broadly across NLP tasks, bridging the gap between static [[Embeddings|word embeddings]] and fully contextual models like [[BERT]].

## The Problem ELMo Solves

Static embeddings (word2vec, GloVe, fastText) assign each word type a single fixed vector regardless of context. The word "bank" gets the same representation whether it means a financial institution or a riverbank. This **polysemy blindness** is a hard ceiling on downstream task quality.

A language model trained to predict surrounding words must, by construction, produce representations that encode context. ELMo extracts those representations and makes them available to any downstream model.

## Architecture

ELMo is built on a **deep bidirectional language model (biLM)** with two main components:

### 1. Character-level CNN Token Encoder

Rather than a learned word embedding table, ELMo uses a character-level convolutional neural network to produce an initial token representation. This gives ELMo robustness to:
- Out-of-vocabulary words
- Morphological variants (plural, tense, etc.)
- Spelling variations and typos

The character CNN output is projected to a fixed dimension (512-d in the NAACL model).

### 2. Bidirectional LSTM Language Model

```
Forward LM:  x_1 → x_2 → ... → x_N   (left-to-right)
Backward LM: x_N → x_{N-1} → ... → x_1  (right-to-left)
```

The forward and backward [[LSTM]] are trained **independently** to maximize log-likelihood of the next (or previous) token. Their hidden states are concatenated at each layer. With L=2 layers, each token position has:

- 1 raw character CNN embedding
- 2 forward LSTM layer states
- 2 backward LSTM layer states

Total: **2L+1 = 5 representations** per token (for L=2).

> [!key-insight] All layers, not just the top
> Prior work used only the top-layer hidden state of a pre-trained LM. ELMo's key architectural contribution is computing a **weighted combination of ALL layer representations** rather than discarding intermediate layers. This is crucial: different layers encode different information, and different tasks benefit from different mixtures.

### 3. Learned Layer Combination

For token position k in a downstream task t, the ELMo representation is:

$$\text{ELMo}_k^t = \gamma^t \sum_{j=0}^{L} s_j^t \cdot h_{k,j}^{LM}$$

where:
- $h_{k,j}^{LM}$ is the j-th layer biLM representation at position k (concatenated forward+backward)
- $s_j^t$ are **softmax-normalized task-specific scalar weights** (learned during downstream training)
- $\gamma^t$ is a **task-specific overall scaling factor** (also learned)
- The sum runs over all L+1 representations: j=0 is the character CNN embedding; j=1,...,L are the biLSTM layers

Both $s_j^t$ and $\gamma^t$ are task parameters, not biLM parameters.

## How ELMo Is Used (Feature-Based Transfer)

1. Pre-train the biLM on a large text corpus (Peters et al. used the 1B Word Benchmark, ~800M tokens).
2. For a downstream task, run the frozen biLM on the task's training and test data to extract per-token layer representations.
3. Concatenate ELMo vectors with the task model's word embeddings at the input layer.
4. Learn task-specific weights ($s_j^t$, $\gamma^t$) jointly with the rest of the task model. The biLM weights are frozen.
5. Optionally, also concatenate ELMo representations at the output layer of the task model.

This is **feature-based transfer**: the pre-trained model is not fine-tuned; it is used as a fixed feature extractor. This makes ELMo compatible with any existing NLP architecture without architectural changes.

## Results

ELMo set new state-of-the-art results on six challenging NLP benchmarks at the time of publication:

| Task | Benchmark | Metric | Gain |
|------|-----------|--------|------|
| Question answering | SQuAD | F1 | +4.7 points |
| Named entity recognition | CoNLL 2003 NER | F1 | +3.5 points |
| Semantic role labeling | OntoNotes SRL | F1 | +3.2 points |
| Coreference resolution | OntoNotes Coref | F1 | +3.2 points |
| Textual entailment | SNLI | Accuracy | +1.0 points |
| Sentiment analysis | SST-5 | Accuracy | +1.0 points |

The consistent gains across tasks with different structures (span prediction, sequence labeling, classification) established that contextual representations transfer broadly.

## What Each Layer Encodes

A key finding in the paper's analysis:

- **Lower biLSTM layers** (closer to the character CNN) tend to encode **syntactic** information: POS tags, morphology, dependency structure.
- **Higher biLSTM layers** capture **semantic** information: word sense disambiguation, coreference.
- Tasks that require syntax (NER, SRL) upweight lower layers. Tasks requiring semantics (WSD) upweight higher layers.

This layer-specialization insight directly influenced subsequent work probing BERT's layers and designing architectures that expose intermediate representations.

## Historical Position

| Era | Method | Representation type |
|-----|--------|---------------------|
| Pre-2013 | word2vec, GloVe | Static, one vector per word type |
| 2018 (ELMo) | biLSTM language model | Contextual, all layers, feature-based |
| 2018 (BERT) | Bidirectional Transformer | Contextual, fine-tuned end-to-end |
| 2018 (GPT) | Unidirectional Transformer | Contextual, fine-tuned left-to-right |

ELMo is the **first contextual embedding method to achieve broad NLP gains**. It proved the concept that pre-trained LM representations are general-purpose. [[BERT]] then showed that a Transformer-based biLM trained with masked language modeling and fine-tuned end-to-end is even stronger. ELMo's feature-based approach was largely superseded by BERT's fine-tuning paradigm for most tasks.

> [!key-insight] The ELMo insight that BERT inherited
> The discovery that different tasks prefer different biLM layers (not just the top) is the conceptual ancestor of BERT layer probing, and motivated including outputs from all Transformer layers when building representations in subsequent models.

## Relationship to LSTM

ELMo is the most prominent application of [[LSTM|bidirectional LSTMs]] in NLP. It demonstrates that LSTMs can serve as effective pre-trained language model backbones — a capability that was not systematically exploited before ELMo. The LSTM's ability to accumulate context over an entire sequence (in both directions) is what makes the representations contextual.

## Limitations

- **Sequential bottleneck**: biLSTMs process tokens one at a time; computation cannot be parallelized across sequence positions, making ELMo slow to apply at scale.
- **Shallow bidirectionality**: forward and backward LMs are trained independently; representations are concatenated rather than jointly computed. [[BERT]]'s masked LM trains deep bidirectional attention directly.
- **Feature-based friction**: requiring a separate biLM inference pass and manual concatenation is more complex than BERT's fine-tuning.
- **LSTM long-range limits**: even with the cell state, biLSTMs degrade on very long-range dependencies compared to Transformers.

## Sources

(Source: [[peters-elmo-2018]])

## Related

[[LSTM]] | [[Embeddings]] | [[BERT]] | [[Transformer Architecture]]
