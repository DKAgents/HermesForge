---
type: insight
date: 2026-12-20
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
# Volume Confirms Breakaway vs Exhaustion Gaps

## Discovery Summary

N150-price-gaps-types and C328-gaps classify breakaway gaps as signals of new trends and exhaustion gaps as trend endings, but do not specify how to distinguish them in real-time. R082-breakouts-must-be-accompanied-by-heavy-volume states that all price pattern breakouts require heavy volume to be valid. Applying R082 to gap analysis: a breakaway gap occurring at a pattern resolution (e.g., triangle) must show volume surge to be valid, whereas an exhaustion gap after a prolonged trend may also show high volume but is often followed by reversal—so volume alone is not sufficient; the gap's location within the trend and pattern context matters.

## Trading Implication

When a gap appears, check if it coincides with a breakout from a consolidation pattern and whether volume expands significantly. If yes, treat as a valid breakaway and trade in gap direction; if the gap occurs after an extended trend with heavy volume but no prior consolidation, consider it a potential exhaustion gap and fade the move.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
