---
address: c-000016
title: RLHF
full_name: Reinforcement Learning from Human Feedback
created: 2026-05-29
tags:
  - concept
  - alignment
  - llm
  - training
type: concept
status: seed
updated: 2026-05-29
---

# RLHF

**Reinforcement Learning from Human Feedback**. A training technique that aligns language model behaviour to human preferences using a reward signal derived from human comparisons rather than hand-crafted rules.

## Origin in LLM Context

Formalised for LLMs by Ouyang et al. ([[OpenAI]], 2022) in [[InstructGPT]]. Earlier work by Christiano et al. (2017) applied it to RL tasks; Stiennon et al. (2020) applied it to summarisation.

## Pipeline

1. **Supervised Fine-Tuning (SFT)**: collect demonstration data from human labellers; fine-tune the base LLM
2. **Reward Modelling**: collect comparison data (labellers rank multiple model outputs); train a reward model (RM) to predict human preferences
3. **RL Optimisation**: use PPO (Proximal Policy Optimisation) to update the SFT model to maximise the RM's score, with a KL-divergence penalty to prevent the model drifting too far from the SFT baseline

## Key Results

- [[InstructGPT]] (1.3B, RLHF-aligned) outperformed [[GPT-3]] (175B, unaligned) on human preference ratings
- Alignment improves **perceived helpfulness** and reduces harmful/toxic outputs without necessarily improving benchmark scores

## Limitations

- Reward hacking: the model can learn to satisfy the reward model without satisfying actual human preferences
- Human labeller variability: the RM inherits labeller biases
- Expensive: requires significant human annotation
- Goodhart's Law: once the RM becomes a target, it ceases to be a good measure

## Successors

- **RLAIF** (RL from AI Feedback): replaces human labellers with another LLM
- **DPO** (Direct Preference Optimisation): eliminates the explicit RM; trains directly on preference pairs
- **Constitutional AI** (Anthropic): uses AI-generated critiques guided by a constitution

## Source

[[InstructGPT-2203.02155]]

## Related

[[InstructGPT]] · [[GPT-3]] · [[Emergent Abilities]] · [[In-Context Learning]] · [[OpenAI]] · [[Long Ouyang]] · [[Transfer Learning]]
