---
type: insight
date: 2027-01-01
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
# Volume confirms breakaway gaps, fades exhaustion gaps

## Discovery Summary

The patterns note (N150-price-gaps-types) identifies breakaway gaps as signals of new trends and exhaustion gaps as trend endings. The rules note (R082-breakouts-must-be-accompanied-by-heavy-volume) states that all breakouts require heavy volume to be valid. Therefore, a breakaway gap must be confirmed by volume surge to distinguish it from a common gap; otherwise it is suspect. Conversely, exhaustion gaps often occur with high volume, but this volume indicates climax rather than continuation, so the correct action is to fade rather than chase.

## Trading Implication

For a breakaway gap, only enter if volume expands significantly; if volume is low, treat it as a common gap and avoid. For an exhaustion gap, use the volume spike as a signal to exit or fade the trend, not to join it.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
