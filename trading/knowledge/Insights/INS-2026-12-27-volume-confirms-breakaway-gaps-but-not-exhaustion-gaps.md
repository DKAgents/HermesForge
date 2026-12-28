---
type: insight
date: 2026-12-27
actionability: 3
connection_type: adds_condition
domains: [concepts, patterns, trading_rules]
sources: ["N150-price-gaps-types", "R082-breakouts-must-be-accompanied-by-heavy-volume", "C328-gaps"]
seed_id: gap_continuation_volume
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume confirms breakaway gaps but not exhaustion gaps

## Discovery Summary

N150-price-gaps-types distinguishes breakaway, runaway/measuring, and exhaustion gaps, while R082-breakouts-must-be-accompanied-by-heavy-volume requires heavier trading activity for a breakout signal to be real. Applying R082 to breakaway gaps means a gap at the start of a new trend should be chased only if confirmed by heavy volume; without volume, it is suspect. Exhaustion gaps, however, signal trend end and should be faded rather than chased, consistent with C328-gaps' directional strength/weakness implications.

## Trading Implication

Classify each gap before acting: if it is a breakaway gap, require a volume surge to trade in the gap direction; if it is an exhaustion gap in a mature trend, do not chase it—look to fade it.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 3/5
