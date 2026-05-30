---
address: c-000002
title: LLM Core Foundational Papers
source_file: .raw/llm-core-papers-260529-1.md
created: 2026-05-29
ingested: 2026-05-29
tags:
  - source
  - llm
  - architecture
  - survey
type: source
status: seed
updated: 2026-05-29
aliases: [LLM Core Foundational Papers]
---

# LLM Core Foundational Papers

A curated survey of the most significant papers tracing the evolution from early sequence-to-sequence models to the modern Transformer architecture and beyond.

## Foundational Architecture Papers

| Paper | Year | Authors | Core Contribution |
|---|---|---|---|
| Attention Is All You Need | 2017 | Vaswani et al. (Google Brain) | Introduced the [[Transformer Architecture]] — eliminated recurrence, enabled massive parallelism |
| BERT | 2018 | Devlin et al. (Google) | Bidirectional pre-training via masked language modelling — transformed NLU |
| Language Models are Unsupervised Multitask Learners | 2019 | Radford et al. (OpenAI) | [[GPT-2]]: scaling reveals multitask capability without fine-tuning |
| Language Models are Few-Shot Learners | 2020 | Brown et al. (OpenAI) | [[GPT-3]]: [[In-Context Learning]] emerges at massive scale |

## Architectural Milestones

- **Bahdanau Attention (2014)**: First attention mechanism in NMT — precursor to the [[Transformer Architecture]]
- **T5 (2019)**: Raffel et al. — unified text-to-text framework for all NLP tasks
- **InstructGPT (2022)**: Ouyang et al. — [[RLHF]] alignment makes models dramatically more useful

## Scaling & Emergence

- **Kaplan Scaling Laws (2020)**: Performance follows predictable power laws over compute, data, and parameters → [[Scaling Laws]]
- **Chinchilla (2022)**: Hoffmann et al. — prior models were over-parameterised / under-trained → [[Chinchilla Scaling Laws]]
- **Emergent Abilities (2022)**: Wei et al. — complex skills appear discontinuously at threshold scale → [[Emergent Abilities]]

## Key Insights

> [!key-insight] The Transformer unlocked everything
> Every subsequent breakthrough — BERT, GPT, T5, InstructGPT — builds directly on the Transformer. The 2017 paper is the true inflection point.

> [!key-insight] Scale is a capability multiplier
> GPT-3 and the Kaplan / Chinchilla scaling laws together established that raw scale produces qualitatively new capabilities ([[In-Context Learning]], [[Emergent Abilities]]) not achievable by architecture changes alone.

## Related Pages

- [[Transformer Architecture]] · [[Attention Mechanism]] · [[BERT]] · [[GPT-2]] · [[GPT-3]]
- [[T5]] · [[InstructGPT]] · [[Scaling Laws]] · [[Chinchilla Scaling Laws]] · [[Emergent Abilities]]
- [[RLHF]] · [[In-Context Learning]]
- Orgs: [[OpenAI]] · [[Google Brain]] · [[DeepMind]]
