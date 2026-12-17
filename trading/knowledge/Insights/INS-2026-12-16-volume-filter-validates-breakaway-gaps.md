---
type: insight
date: 2026-12-16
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
# Volume filter validates breakaway gaps

## Discovery Summary

N150-price-gaps-types defines breakaway gaps as new-trend signals and island reversals as exhaustion plus opposite breakaway gaps. R082-breakouts-must-be-accompanied-by-heavy-volume states that pattern breakouts are valid only with heavier trading activity. C328-gaps says up gaps generally show strength, but not all gaps are equal. Therefore, a gap should be treated as a true breakaway gap only if volume expands; without volume confirmation it is more likely a common gap or a weak signal.

## Trading Implication

Do not chase a gap as a trend-starting breakaway unless volume is clearly heavier than recent bars; likewise, wait for heavy volume on the second gap of an island reversal before taking the reversal trade.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
