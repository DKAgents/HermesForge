---
type: insight
date: 2026-12-01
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
# Volume Confirms Gap Breakouts

## Discovery Summary

N150-price-gaps-types and C328-gaps explain that breakaway gaps signal new trends while exhaustion gaps signal endings, but they don't specify how to distinguish them at the moment of occurrence. R082-breakouts-must-be-accompanied-by-heavy-volume states that all breakouts from patterns require heavy volume to be valid. Since gaps are breakout events, the volume rule provides a key filter: a breakaway gap should be confirmed by a surge in volume, while an exhaustion gap may also show high volume but fails to produce follow-through, often leading to a reversal that can form an island reversal as described in N150.

## Trading Implication

When a gap appears, check volume immediately: if volume is not heavy, treat the gap as a common gap and avoid chasing. If volume is heavy, look for continuation to confirm a breakaway; if price stalls and reverses on heavy volume at trend extremes, consider exhaustion and prepare for a counter-trend move.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[INS-2026-09-22-volume-confirms-gap-breakout-validity|Volume confirms gap breakout validity]]
