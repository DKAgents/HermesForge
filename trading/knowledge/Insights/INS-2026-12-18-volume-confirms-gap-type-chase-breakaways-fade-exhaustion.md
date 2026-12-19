---
type: insight
date: 2026-12-18
actionability: 3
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
# Volume confirms gap type; chase breakaways, fade exhaustion

## Discovery Summary

C328-gaps says an up gap is generally strength, but N150-price-gaps-types shows exhaustion gaps can also be up gaps and signal trend end. R082-breakouts-must-be-accompanied-by-heavy-volume adds the missing filter: a breakaway gap is only valid if it occurs with heavier volume. This means gap location must be combined with volume confirmation before classifying a gap as a continuation signal versus an exhaustion/fade signal.

## Trading Implication

Treat a gap as a breakout/continuation signal only if volume expands at the gap; otherwise treat it as common or suspect. If an exhaustion gap is followed by an opposite-direction breakaway gap on heavy volume, treat that as a reversal/fade setup.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 3/5
