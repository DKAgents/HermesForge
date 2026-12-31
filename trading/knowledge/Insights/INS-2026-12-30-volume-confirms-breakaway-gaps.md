---
type: insight
date: 2026-12-30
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
# Volume confirms breakaway gaps

## Discovery Summary

Breakaway gaps signal the start of a new trend (N150-price-gaps-types), but per R082-breakouts-must-be-accompanied-by-heavy-volume, any breakout must be accompanied by heavier volume to be valid. Therefore, a breakaway gap on high volume is a reliable breakout signal, while a gap on low volume is more likely a common gap or a false breakout. Exhaustion gaps, which signal trend end, do not require volume confirmation and may even occur on low volume.

## Trading Implication

Trade breakaway gaps only when they occur on above-average volume; treat low-volume gaps as unreliable and avoid chasing them.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
