---
type: insight
date: 2026-12-14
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
# Use volume to validate breakaway gaps and avoid exhaustion

## Discovery Summary

N150-price-gaps-types defines breakaway gaps as new-trend signals and exhaustion gaps as end-of-trend signals, while C328-gaps warns that an up/down gap only indicates strength/weakness. R082-breakouts-must-be-accompanied-by-heavy-volume provides the missing filter: a gap acting as a breakout is only trustworthy if heavier volume accompanies it. Without that volume confirmation, a gap should be treated as a common or uncertain gap rather than a trade signal.

## Trading Implication

Do not chase a gap based on type alone; wait for heavier volume at the gap/breakout. Enter on breakaway gaps with volume expansion, and stay out or manage risk when volume fails to confirm.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
