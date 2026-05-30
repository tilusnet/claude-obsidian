---
address: c-000017
title: In-Context Learning
created: 2026-05-29
tags:
  - concept
  - llm
  - prompting
  - behaviour
type: concept
status: seed
updated: 2026-05-29
---

# In-Context Learning

The ability of a large language model to perform a new task by reading **examples or instructions in the prompt** — without any gradient updates or fine-tuning. First formally demonstrated at scale by [[GPT-3]].

## Definition

Given a prompt containing:
- A task description, and/or
- K input-output demonstration examples (few-shot)

The model produces a correct output for a new input that follows the same pattern — without any parameter updates.

## Why It Happens

The exact mechanism is debated, but leading hypotheses:
1. **Task recognition**: the model pattern-matches the prompt to tasks seen during pre-training
2. **Bayesian inference**: the demonstrations act as evidence that updates a learned implicit prior over tasks
3. **Algorithm simulation**: the model learns to execute "gradient descent in the forward pass" on demonstration examples (Akyürek et al., 2022)

## Scale Dependency

In-context learning is an [[Emergent Abilities|emergent ability]]:
- [[GPT-2]] (1.5B): minimal few-shot generalisation
- [[GPT-3]] (175B): strong few-shot performance across diverse tasks

## Forms

| Mode | Prompt contents | Typical use |
|---|---|---|
| Zero-shot | Task description only | Capabilities present at training |
| One-shot | 1 demonstration | Data-scarce tasks |
| Few-shot | 2–100 demonstrations | Most task adaptation |

## Relation to Fine-Tuning

ICL is more flexible (no training data labelling required, no compute for gradient updates) but generally weaker than fine-tuning on the same task. [[InstructGPT]] / [[RLHF]] fine-tuning bridges this gap by making the base model more receptive to instructions.

## Related

[[GPT-3]] · [[GPT-2]] · [[Emergent Abilities]] · [[InstructGPT]] · [[RLHF]] · [[Scaling Laws]]
