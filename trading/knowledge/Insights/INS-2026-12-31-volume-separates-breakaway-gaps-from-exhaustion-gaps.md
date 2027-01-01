---
type: insight
date: 2026-12-31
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
# Volume separates breakaway gaps from exhaustion gaps

## Discovery Summary

N150-price-gaps-types defines breakaway, runaway, exhaustion, and common gaps, while C328-gaps notes that up/down gaps signal strength or weakness. R082-breakouts-must-be-accompanied-by-heavy-volume adds the missing condition: a valid breakout at pattern resolution must occur on heavier volume. Therefore, a gap breaking out of consolidation on volume is a genuine breakaway gap to follow, whereas a gap late in a trend is more likely an exhaustion gap and should not be chased.

## Trading Implication

When a gap occurs at a consolidation breakout, only trade in the gap direction if volume expands; otherwise treat it as suspect. If a gap appears after an extended trend, treat it as a potential exhaustion gap and avoid chasing — consider fading or taking profits.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
