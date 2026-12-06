---
type: insight
date: 2026-12-05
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
# Volume Validates Breakaway Gaps

## Discovery Summary

R082 states that pattern breakouts require heavy volume to be valid. Breakaway gaps, as defined in N150 and C328, are essentially breakouts from consolidation. Thus, a breakaway gap should be accompanied by a volume surge; without it, the gap is likely a common gap, not a trend-start signal. Exhaustion gaps may also show high volume, but their location at trend end differentiates them from breakaway gaps.

## Trading Implication

When a gap occurs after consolidation, check volume: if volume is not clearly above average, treat it as a common gap and avoid chasing; if volume is high, consider it a valid breakaway gap and trade in the gap direction.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
