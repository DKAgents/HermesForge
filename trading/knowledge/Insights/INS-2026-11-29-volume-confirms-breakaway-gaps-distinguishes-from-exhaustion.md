---
type: insight
date: 2026-11-29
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
# Volume Confirms Breakaway Gaps, Distinguishes from Exhaustion

## Discovery Summary

The gap types note (N150-price-gaps-types) defines breakaway gaps as trend-starting signals and exhaustion gaps as trend-ending signals, but does not specify how to confirm them. The breakout rule (R082-breakouts-must-be-accompanied-by-heavy-volume) states that pattern breakouts need heavy volume to be valid. Applying this rule to gaps: a breakaway gap must be accompanied by a volume surge to be considered a valid trend-start signal, while a common gap or exhaustion gap typically lacks sustained heavy volume. This adds a volume confirmation condition to gap analysis, helping traders distinguish between a gap to chase (breakaway with volume) and a gap to fade (exhaustion with volume spike but price reversal).

## Trading Implication

When a gap occurs, check volume: if volume is heavy and price continues in the gap direction, treat it as a breakaway gap and consider entering with the trend; if volume is high but price stalls or reverses, treat it as an exhaustion gap and consider fading the move. Avoid chasing gaps without volume confirmation.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
