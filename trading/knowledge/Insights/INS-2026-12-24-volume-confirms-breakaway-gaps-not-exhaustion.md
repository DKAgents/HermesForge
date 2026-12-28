---
type: insight
date: 2026-12-24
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
# Volume Confirms Breakaway Gaps, Not Exhaustion

## Discovery Summary

N150-price-gaps-types and C328-gaps classify gaps into breakaway, runaway, and exhaustion types, with breakaway gaps signaling new trends and exhaustion gaps signaling trend ends. R082-breakouts-must-be-accompanied-by-heavy-volume states that all price pattern breakouts require heavy volume to be valid. Therefore, a breakaway gap—being a breakout from a trading range—must be accompanied by high volume to confirm its validity; without volume, it may be a false signal or misidentified exhaustion gap.

## Trading Implication

When a gap appears at a support/resistance level, check volume: if volume is heavy and the gap is in the direction of a potential new trend, treat it as a valid breakaway and consider chasing. If volume is light or the gap occurs after a prolonged move, treat it with suspicion and consider fading it as a potential exhaustion gap.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[C334-resistance-level|Resistance Level]]
