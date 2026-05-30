---
address: c-000012
title: InstructGPT
created: 2026-05-29
tags:
  - concept
  - model
  - llm
  - alignment
  - openai
type: concept
status: seed
updated: 2026-05-29
---

# InstructGPT

(Ouyang et al., [[OpenAI]], 2022). The paper that proved **[[RLHF]]** (Reinforcement Learning from Human Feedback) substantially improves model helpfulness and reduces harmful outputs — even when using a much smaller model than [[GPT-3]].

## Paper

"Training Language Models to Follow Instructions with Human Feedback" — Ouyang et al., 2022

## Core Contribution

GPT-3, despite its scale, often produced outputs that were unhelpful, harmful, or didn't follow instructions. InstructGPT fixed this via a three-stage RLHF pipeline:

1. **Supervised fine-tuning (SFT)**: fine-tune GPT-3 on human-written demonstrations of good responses
2. **Reward modelling (RM)**: train a reward model on human preference comparisons between model outputs
3. **PPO optimisation**: use proximal policy optimisation to maximise the reward model's score

Result: a 1.3B InstructGPT model was preferred by human raters over the 175B [[GPT-3]] base model.

## Key Finding

> Alignment techniques can yield capability gains that outpace raw scale.

A model 100× smaller, when properly aligned, outperforms a larger unaligned model on human preference benchmarks. This decoupled model quality from model size.

## Legacy

InstructGPT is the direct ancestor of ChatGPT and the instruction-following paradigm. [[RLHF]] became the standard alignment technique for subsequent LLMs.

## Related

[[RLHF]] · [[GPT-3]] · [[In-Context Learning]] · [[OpenAI]] · [[Scaling Laws]]
