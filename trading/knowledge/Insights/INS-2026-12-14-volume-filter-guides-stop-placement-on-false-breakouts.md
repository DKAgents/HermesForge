---
type: insight
date: 2026-12-14
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume filter guides stop placement on false breakouts

## Discovery Summary

N013 and N028 both identify light-volume upside breakouts followed by heavy-volume declines as classic bull traps. R052 lists volume as a reliability filter but does not specify stop adjustments. Combining them, a light-volume breakout should be treated as suspect; if entered, stops should be placed tighter—just below the breakout level—to mitigate the high probability of reversal.

## Trading Implication

Before entering a breakout, check volume: if it is not heavy, either stand aside or place a stop just below the breakout level, as the signal is likely false.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
