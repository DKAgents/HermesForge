---
type: insight
date: 2026-12-04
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
# Volume confirms breakaway gap validity

## Discovery Summary

The 'Price Gaps Types' note (N150) identifies breakaway gaps as signals of new trends, but the rule 'Breakouts Must Be Accompanied by Heavy Volume' (R082) states that all pattern breakouts require heavier trading activity to be valid. Since a breakaway gap is essentially a breakout, this rule adds a critical condition: without a volume surge, the gap may be a common gap rather than a true trend-initiating signal. This synthesis bridges gap classification and breakout confirmation.

## Trading Implication

When a gap appears, check for a volume surge before treating it as a breakaway gap. If volume is low, treat it as a common gap that is likely to be filled, and avoid chasing the move.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[N150-price-gaps-types|Price Gaps Types]]
