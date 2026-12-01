---
type: insight
date: 2026-11-30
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
# Volume confirms gap-type breakout validity

## Discovery Summary

The pattern note 'N150-price-gaps-types' defines breakaway gaps as signals of new trends, while 'R082-breakouts-must-be-accompanied-by-heavy-volume' states that all breakouts need heavy volume to be valid. Together, they imply that a breakaway gap only becomes a valid trade signal if it occurs on unusually high volume, otherwise it may be a false breakout. Similarly, an exhaustion gap (end of trend) should be confirmed by volume spikes to avoid fading a strong trend prematurely.

## Trading Implication

When a breakaway gap appears, check volume: if volume is significantly above average, trade in the gap direction; if volume is low, treat it as suspect and wait for confirmation. For exhaustion gaps, only fade when volume is extreme, as low-volume gaps may not signal a reversal.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
