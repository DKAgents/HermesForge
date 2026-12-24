---
type: insight
date: 2026-12-23
actionability: 4
connection_type: creates_filter
domains: [concepts, patterns, rules]
sources: ["N150-price-gaps-types", "R082-breakouts-must-be-accompanied-by-heavy-volume", "C328-gaps"]
seed_id: gap_continuation_volume
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume confirms breakaway gaps; filters false signals

## Discovery Summary

N150-price-gaps-types classifies breakaway gaps as start-of-trend signals, but R082-breakouts-must-be-accompanied-by-heavy-volume requires heavier trading activity to validate any real breakout. C328-gaps reinforces that gaps themselves are significant but does not distinguish valid breakaway gaps from common noise. Therefore, a breakaway gap should only be treated as a true trend-start signal if it occurs on a clear volume surge; otherwise it is suspect and should not be chased.

## Trading Implication

When a gap appears at a potential breakout, check volume on the gap bar: only enter or add on a breakaway gap confirmed by heavy volume, and fade or stand aside if volume is flat or weak.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**creates_filter** — Actionability score: 4/5
