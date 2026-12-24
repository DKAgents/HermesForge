---
type: insight
date: 2026-12-23
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, risk_guidelines, rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Breakouts and False Breakout Stops

## Discovery Summary

N013's volume filter (valid upside breakouts need heavy volume) combined with R052's confirmation filters (close beyond resistance, percentage penetration) directly addresses the bull trap pattern in N028. A light-volume breakout followed by a heavy-volume decline is a negative chart combination signaling a false breakout. This sequence provides a specific rule for stop placement: if a breakout lacks volume confirmation, place stops tighter or avoid entry; if the heavy-volume decline occurs, exit immediately.

## Trading Implication

Traders should require volume confirmation on breakouts and use the light-volume breakout/heavy-volume decline sequence as a stop trigger or immediate exit signal to avoid bull traps.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
