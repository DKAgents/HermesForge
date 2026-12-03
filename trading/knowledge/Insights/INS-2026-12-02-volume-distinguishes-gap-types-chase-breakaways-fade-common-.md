---
type: insight
date: 2026-12-02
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
# Volume distinguishes gap types: chase breakaways, fade common gaps

## Discovery Summary

N150-price-gaps-types separates common, breakaway, runaway, and exhaustion gaps, while C328-gaps notes that up/down gaps show strength/weakness. R082-breakouts-must-be-accompanied-by-heavy-volume adds the missing filter: a gap is only a valid breakout signal if it appears on heavy volume. Therefore, a high-volume gap at a pattern boundary is a breakaway gap to trade in the gap's direction, while a low-volume gap is likely a common gap and should not be chased.

## Trading Implication

Before acting on a gap, check volume: if the gap occurs with a volume surge at a breakout level, treat it as a valid breakaway signal; if volume is flat or low, avoid chasing and expect the gap to be unreliable.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
