---
address: c-000024
title: "Training Language Models to Follow Instructions with Human Feedback"
type: source
status: seed
created: 2026-05-29
updated: 2026-05-29
tags:
  - source
  - arxiv
  - instructgpt
  - rlhf
  - alignment
  - year/2022
source_file: .raw/summaries/papers/instructgpt-2203.02155.md
arxiv_id: "2203.02155"
---

# Training Language Models to Follow Instructions with Human Feedback (InstructGPT)

**Authors:** [[Long Ouyang]], Jeff Wu, et al. (20 authors) · **Year:** 2022 · arXiv:2203.02155 · [[OpenAI]]

## Core Contribution

[[InstructGPT]]: [[RLHF]] pipeline (SFT → Reward Model → PPO) applied to [[GPT-3]]. A 1.3B aligned model preferred over 175B unaligned GPT-3 by human raters.

## Three-Stage Pipeline

1. **SFT** — supervised fine-tuning on human demonstrations
2. **Reward Model** — trained on human preference comparisons
3. **PPO** — RL optimisation with KL penalty to prevent over-optimisation

## Key Finding

Alignment multiplies effective capability. 100× smaller model wins on human preference when properly aligned. Scale without alignment is wasteful.

## Legacy

Direct ancestor of ChatGPT, GPT-4, Claude. RLHF became the industry standard alignment technique.

## Related

[[InstructGPT]] · [[RLHF]] · [[GPT-3]] · [[Long Ouyang]] · [[OpenAI]]
