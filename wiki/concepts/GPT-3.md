---
address: c-000010
title: GPT-3
full_name: Generative Pre-trained Transformer 3
created: 2026-05-29
tags:
  - concept
  - model
  - llm
  - openai
type: concept
status: seed
updated: 2026-05-29
---

# GPT-3

**Generative Pre-trained Transformer 3** (Brown et al., [[OpenAI]], 2020). The paper that formally introduced and demonstrated **[[In-Context Learning]]** at scale. At 175B parameters, GPT-3 showed that providing a few examples in the prompt is sufficient for a model to perform complex tasks without any gradient updates.

## Paper

"Language Models are Few-Shot Learners" — Brown et al., 2020

## Core Contribution

GPT-3 proved that **scale unlocks in-context learning**: the model reads examples in the prompt and generalises from them — no fine-tuning required. This shifted the paradigm from "pre-train → fine-tune" toward "pre-train → prompt."

Three learning modes demonstrated:
- **Zero-shot**: task description only, no examples
- **One-shot**: one example
- **Few-shot**: up to ~100 examples in the prompt

## Architecture

- Decoder-only [[Transformer Architecture]], same as [[GPT-2]]
- **175 billion parameters** (10× larger than the previous largest model)
- Trained on ~570GB filtered text (Common Crawl + WebText + books + Wikipedia)
- 96 attention layers, 96 heads, 12,288 model dimension

## Why It Was a Turning Point

GPT-3 established that:
1. Scale alone creates qualitatively new capabilities ([[Emergent Abilities]])
2. Prompting can substitute for fine-tuning in many settings
3. The gap between language modelling and task performance is bridgeable with enough scale

## Limitations & Follow-ups

- Costly to fine-tune → led to [[InstructGPT]] via [[RLHF]]
- [[Chinchilla Scaling Laws]] (2022) showed GPT-3 was over-parameterised for its training budget — a smaller model trained on more data would match or beat it

## Related

[[GPT-2]] · [[In-Context Learning]] · [[Emergent Abilities]] · [[InstructGPT]] · [[Scaling Laws]] · [[Chinchilla Scaling Laws]] · [[Transformer Architecture]] · [[OpenAI]]
