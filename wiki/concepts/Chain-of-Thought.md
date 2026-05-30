---
address: c-000042
title: Chain-of-Thought
type: concept
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - concept
  - prompting
  - reasoning
  - llm
---

# Chain-of-Thought

A prompting technique (and capability) where a language model generates intermediate reasoning steps before producing a final answer. First systematically studied by Wei et al. at Google Brain (2022).

## Core Idea

Instead of prompting: `Q: Roger has 5 tennis balls... A: 11`

Chain-of-thought prompts: `Q: Roger has 5 tennis balls... A: Roger started with 5 balls. He bought 2 cans of 3 balls each = 6 balls. 5 + 6 = 11.`

The explicit reasoning trace substantially improves accuracy on multi-step problems.

## Relation to [[Emergent Abilities]]

Chain-of-thought is itself an emergent ability — it only works at sufficient scale (roughly >100B parameters). In smaller models, explicit reasoning steps hurt performance. [[Jason Wei]] documented it as one of the canonical examples of emergence.

## Relation to [[In-Context Learning]]

CoT is an extension of few-shot [[In-Context Learning]]: demonstrations include reasoning chains, not just answer labels. The model learns the reasoning format from examples.

## Variants

- **Zero-shot CoT**: "Let's think step by step" appended to prompt (Kojima et al., 2022) — no demonstrations needed
- **Self-consistency**: sample multiple reasoning paths, take majority vote
- **Tree-of-Thoughts**: branch and evaluate multiple reasoning paths

## Related

[[In-Context Learning]] · [[Emergent Abilities]] · [[GPT-3]] · [[Jason Wei]] · [[RLHF]]
