---
type: insight
date: 2026-12-12
actionability: 4
connection_type: adds_condition
domains: [concepts, patterns, rules]
sources: ["N150-price-gaps-types", "R082-breakouts-must-be-accompanied-by-heavy-volume", "C328-gaps"]
seed_id: gap_continuation_volume
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume Confirmation Distinguishes Chasable vs Fading Gaps

## Discovery Summary

The gap types note (N150) identifies breakaway/runaway gaps as trend signals and exhaustion gaps as reversals, but does not specify how to differentiate them. The rule R082 states that all pattern breakouts require heavy volume to be valid. Combining these, volume becomes the discriminating factor: a gap with a volume surge likely signals a true breakaway/runaway (chase), while a gap with low volume likely indicates a common or exhaustion gap (fade).

## Trading Implication

Before acting on any gap, check volume. If volume surges in the gap direction, treat it as a valid breakaway/runaway and consider entering; if volume is weak, treat it as an exhaustion/common gap and consider fading or standing aside.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
