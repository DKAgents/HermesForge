---
type: insight
date: 2026-12-06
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
# Volume confirms breakaway gaps; exhaustion gaps end trends

## Discovery Summary

N150-price-gaps-types says breakaway gaps start new trends and exhaustion gaps end them, while R082-breakouts-must-be-accompanied-by-heavy-volume says a valid breakout needs a volume surge. Combining them creates a filter: only treat a gap as a tradable breakout if it is a breakaway gap confirmed by expanding volume; low-volume gaps are more likely common gaps. The position in the trend must be assessed first because a high-volume gap after a long move could be an exhaustion gap, not a continuation breakout, so R082 should not be applied mechanically. This also nuances C328-gaps' general 'up gap = strength' statement.

## Trading Implication

Classify the gap by trend position before acting; chase breakaway/runaway gaps only when volume expands, and treat late-trend gaps as potential exhaustion signals rather than buying strength.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**creates_filter** — Actionability score: 4/5
