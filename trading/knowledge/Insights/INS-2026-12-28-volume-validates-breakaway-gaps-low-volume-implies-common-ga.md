---
type: insight
date: 2026-12-28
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
# Volume validates breakaway gaps; low volume implies common gap

## Discovery Summary

N150-price-gaps-types identifies breakaway gaps as signals of new trends and notes that island reversals consist of an exhaustion gap followed by a breakaway gap. R082-breakouts-must-be-accompanied-by-heavy-volume supplies the missing validation: a gap should be treated as a genuine breakaway gap only if trading volume expands, otherwise it is likely a common gap. For island reversals, the second breakaway gap also needs heavy volume to confirm the reversal rather than a false move.

## Trading Implication

Do not chase a gap as a breakout unless volume is clearly heavier; wait for the volume surge. If volume is absent, treat the gap as a common gap and avoid entering in the direction of the gap.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
