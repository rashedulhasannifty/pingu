---
title: Iterated Distillation and Amplification
type: concept
created: 2026-04-08
updated: 2026-04-08
tags: [ai, technical, training, self-improvement]
sources: ["[[ai-2027]]"]
---

# Iterated Distillation and Amplification (IDA)

A training paradigm where AI systems improve themselves through a two-step loop: amplify a model's performance by spending more resources, then distill that performance into a faster/cheaper model. Repeat. Originally proposed by [Paul Christiano (2018)](https://ai-alignment.com/iterated-distillation-and-amplification-157debfd1616).

## The two steps

### 1. Amplification
Given a model M₀, spend **orders of magnitude more compute** to get better outputs:
- Let the model think longer
- Run many copies in parallel
- Use an equally intense evaluation/curation process to keep only the best answers
- Result: Amp(M₀) — expensive but higher quality

### 2. Distillation
Train a new model M₁ to **imitate Amp(M₀)** — achieving the same quality but faster and cheaper.
- M₁ should be genuinely smarter, not just a compressed copy
- Now repeat: Amplify M₁ → Distill into M₂ → ...

## Historical precedent: AlphaGo

AlphaGo was trained exactly this way:
- **Amplification**: Monte-Carlo Tree Search + self-play (spend massive compute to find good moves)
- **Distillation**: Reinforcement learning (train the network to internalize those insights)
- Result: superhuman Go performance

## In the AI 2027 scenario

By March 2027, [[OpenBrain]] uses IDA to achieve **superhuman coding**:

**Amplification step for Agent-3:**
- Agent-3 thinks longer, uses tools, consults other AIs
- Often realizes mistakes or finds new insights during extended thinking
- Produces labeled trajectories (attempt + success/failure)
- Includes Best-of-N on verifiable tasks, keeping best trajectories

**Distillation step for Agent-3:**
- Policy-gradient RL algorithms (improved descendants of PPO)
- Distill what Agent-3 concludes after a lot of thinking into single steps
- This improves single-step reasoning, which then improves extended thinking, which then...

The key unlock: **models became good enough at verifying subjective outputs** (not just math/code with clear answers), allowing IDA to work on a much broader range of tasks.

## Why it's powerful

IDA creates a **genuine self-improvement loop**:
1. Extended thinking produces training data showing what "good reasoning" looks like
2. Training internalizes that reasoning, making the base model smarter
3. The smarter base model produces even better extended thinking
4. Repeat

This is the specific mechanism behind the [[Intelligence explosion]] in the scenario.

## Limitations

- Early versions (pre-2027) only worked on **easily verifiable tasks** (math, coding with clear answers) because amplification needs a ground-truth signal
- Scaling requires good evaluation of subjective/open-ended work
- Diminishing returns eventually bite — you can't distill infinitely

## Related pages

- [[Intelligence explosion]]
- [[AI R&D progress multiplier]]
- [[Neuralese recurrence]]
- [[OpenBrain]]
- [[ai-2027|AI 2027]]
