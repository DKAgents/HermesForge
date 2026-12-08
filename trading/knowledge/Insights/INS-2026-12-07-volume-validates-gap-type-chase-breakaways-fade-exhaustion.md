---
type: insight
date: 2026-12-07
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
# Volume validates gap type: chase breakaways, fade exhaustion

## Discovery Summary

R082-breakouts-must-be-accompanied-by-heavy-volume states that all price pattern breakouts require heavy volume to be valid. N150-price-gaps-types and C328-gaps identify breakaway, runaway, and exhaustion gaps with distinct trend implications. Combining these, a gap is only a valid breakout (chase) if heavy volume accompanies it early in a trend; a gap on heavy volume after an extended move is more likely an exhaustion gap (fade), while low-volume gaps are common and unreliable.

## Trading Implication

When a gap occurs, evaluate its location in the trend and the volume profile: chase if it is a breakaway/runaway gap with heavy volume near a breakout, fade if it is a high-volume gap after a sustained move, and ignore low-volume gaps.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**creates_filter** — Actionability score: 4/5
