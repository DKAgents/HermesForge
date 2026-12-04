---
type: insight
date: 2026-12-03
actionability: 3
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
# Volume filter distinguishes tradable gap types

## Discovery Summary

N150-price-gaps-types classifies gaps as breakaway, runaway, or exhaustion, but it does not give a validity condition. C328-gaps adds that up gaps signal strength and down gaps weakness. Applying R082-breakouts-must-be-accompanied-by-heavy-volume supplies that filter: a breakaway/runaway gap is worth trading in its direction only when the breakout move has heavier volume; an exhaustion gap, especially as the first half of an island reversal, should be treated as a fade rather than a chase. Without volume confirmation, a gap is ambiguous and should be treated as a common gap.

## Trading Implication

Wait for volume expansion before chasing any breakaway or runaway gap; if a gap occurs near what appears to be trend exhaustion, use it as a reversal/fade signal rather than continuation.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**creates_filter** — Actionability score: 3/5
