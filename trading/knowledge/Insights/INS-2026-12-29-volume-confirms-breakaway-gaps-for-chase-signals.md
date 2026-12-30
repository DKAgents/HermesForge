---
type: insight
date: 2026-12-29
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
# Volume confirms breakaway gaps for chase signals

## Discovery Summary

N150-price-gaps-types identifies breakaway gaps as signals of new trend starts, while R082-breakouts-must-be-accompanied-by-heavy-volume states that all pattern breakouts require heavy volume to be valid. C328-gaps reinforces that gap direction reflects strength/weakness but doesn't address volume. Combining these, a breakaway gap (especially up) should be treated as a valid chase only when accompanied by heavy volume; without it, the gap is likely common or false, warranting caution rather than entry.

## Trading Implication

When a breakaway gap occurs, check volume: if volume is heavy, enter in the gap direction; if volume is light, avoid chasing and consider the gap a false signal or common gap.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
