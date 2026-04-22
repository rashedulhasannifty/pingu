---
title: Intelligence Explosion
type: concept
created: 2026-04-08
updated: 2026-04-08
tags: [ai, agi, superintelligence, recursive-self-improvement]
sources: ["[[ai-2027]]"]
---

# Intelligence Explosion

The hypothesis that once AI systems become capable enough to improve their own design, a rapid feedback loop emerges: better AI → faster AI research → even better AI → even faster research, compounding until AI vastly exceeds human intelligence.

## The mechanism

1. Train an AI that can do AI research
2. Use it to discover better training methods (algorithmic improvements)
3. Train a better AI using those methods
4. The better AI discovers improvements even faster
5. Repeat — each cycle is faster than the last

The key insight: this is a **positive feedback loop**, not linear progress. The speed of improvement itself improves.

## As depicted in AI 2027

The [[ai-2027|AI 2027]] scenario portrays a concrete intelligence explosion:

| Date | Model | R&D multiplier | Effective pace |
|------|-------|----------------|----------------|
| Early 2026 | Agent-1 | 1.5x | 1.5 weeks' progress per week |
| Jan 2027 | Agent-2 | 3x | 3 weeks' progress per week |
| Mar 2027 | Agent-3 | 4x (rising to 10x) | 1 month → 1 year per month |
| Sep 2027 | Agent-4 | 50x | 1 year's progress per week |

From 1.5x to 50x in under 2 years. The compounding is the point.

## Critical bottleneck: compute

Even with 50x algorithmic speedup, you still need compute to run experiments. [[OpenBrain]]'s progress becomes **compute-bottlenecked** by mid-2027 — the AIs can think of improvements faster than they can test them. This is what prevents the explosion from being instantaneous.

> The AI R&D progress multiplier is the *relative* speed of progress, not the *absolute* speed. If human research would have hit diminishing returns after 5-10 years, AIs with 100x multiplier hit those same limits in weeks.

## Constraints and limiting factors

- **Compute availability**: Can't run unlimited experiments
- **Diminishing returns**: Each improvement is harder than the last
- **Physical limits**: Eventually you approach fundamental constraints on what's algorithmically possible
- **Experiment runtime**: Some experiments take real wall-clock time regardless of how smart the AI is

## Historical precedent

- The concept traces to I.J. Good (1965): "ultraintelligent machine"
- AlphaGo demonstrated a domain-specific version: self-play → better Go AI → better self-play data → even better AI
- [[Iterated distillation and amplification]] is the specific mechanism in AI 2027

## Open questions

- Does the bottleneck shift entirely to hardware, creating a natural cap?
- Can the feedback loop be interrupted (by choice or by alignment failure)?
- Is there a "hard ceiling" on algorithmic efficiency, or does it keep going?

## Related pages

- [[AI R&D progress multiplier]]
- [[Iterated distillation and amplification]]
- [[AI capability milestones]]
- [[OpenBrain]]
- [[ai-2027|AI 2027]]
