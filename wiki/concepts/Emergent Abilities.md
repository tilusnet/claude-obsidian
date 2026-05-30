---
address: c-000015
title: Emergent Abilities
created: 2026-05-29
tags:
  - concept
  - scaling
  - llm
  - behaviour
type: concept
status: seed
updated: 2026-05-29
---

# Emergent Abilities

(Wei et al., Google, 2022). The observation that certain complex capabilities in large language models do not appear gradually with scale, but instead **emerge discontinuously** — absent below a threshold, present above it.

## Paper

"Emergent Abilities of Large Language Models" — Wei et al., 2022

## Core Finding

When plotting model performance on tasks like multi-step arithmetic reasoning, chain-of-thought reasoning, and analogical reasoning against model scale:

- Performance is **near-zero** below a threshold (e.g., <10B parameters)
- Performance **jumps sharply** above that threshold
- The threshold is task-dependent

This contrasts with the smooth power-law improvement predicted by [[Scaling Laws]].

## Examples of Emergent Abilities

- Multi-step arithmetic (only appears at large scale)
- Chain-of-thought reasoning
- Analogical reasoning (word analogies)
- Instruction following (partially — though [[InstructGPT]] shows [[RLHF]] helps)
- Code generation

## Controversy

The discontinuity framing has been challenged:

- Some researchers argue emergence is an artifact of **metric choice** (non-smooth metrics create apparent jumps from smooth underlying capability)
- Continuous metrics on the same tasks often show smooth improvement
- The "emergence" may be more "emergent measurement" than emergent capability

## Relation to [[In-Context Learning]]

[[GPT-3]]'s few-shot [[In-Context Learning]] is itself an emergent ability — it did not appear in GPT-2 at 1.5B parameters but appeared sharply at 175B.

## Source

[[Emergent-Abilities-2206.07682]]

## Related

[[Scaling Laws]] · [[Chinchilla Scaling Laws]] · [[GPT-3]] · [[In-Context Learning]] · [[Chain-of-Thought]] · [[RLHF]] · [[Jason Wei]] · [[Colin Raffel]]
