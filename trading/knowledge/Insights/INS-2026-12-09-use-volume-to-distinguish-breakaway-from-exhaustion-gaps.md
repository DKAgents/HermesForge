---
type: insight
date: 2026-12-09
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
# Use Volume to Distinguish Breakaway from Exhaustion Gaps

## Discovery Summary

N150-price-gaps-types categorizes gaps as breakaway, runaway, or exhaustion but lacks a real-time validation method. R082-breakouts-must-be-accompanied-by-heavy-volume supplies that missing condition: a genuine breakout gap must occur on a volume surge. Therefore, a gap appearing without heavy volume is more likely a common gap, while a gap with high volume after a consolidation can be treated as a valid breakaway or runaway gap. Exhaustion gaps remain a caveat because they also occur on strong volume at the end of an extended trend, so context of prior trend length is still needed.

## Trading Implication

Before chasing any gap, check that volume expands significantly; if volume is absent, label the gap common and fade or stand aside. When a gap occurs with heavy volume after a long trend, treat it as a potential exhaustion gap and wait for reversal confirmation instead of entering in the gap direction.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
