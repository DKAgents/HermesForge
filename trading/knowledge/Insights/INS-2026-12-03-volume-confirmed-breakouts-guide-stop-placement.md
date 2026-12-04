---
type: insight
date: 2026-12-03
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, risk guidelines]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Breakouts Guide Stop Placement

## Discovery Summary

N013 and N028 both indicate that a light-volume upside breakout followed by heavy-volume decline signals a bull trap. R052 provides confirmation filters (close beyond resistance, percentage penetration, volume check). Combining these, a trader can require volume confirmation before accepting a breakout, and if a breakout occurs on light volume, place stops tighter or below the breakout level to exit quickly if heavy-volume selling begins.

## Trading Implication

After a breakout, check volume: if light, avoid new longs and set stops just below the breakout level; if heavy, hold with normal stop. A heavy-volume decline after light-volume breakout triggers immediate exit.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
