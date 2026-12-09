---
type: insight
date: 2026-12-08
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
# Volume-confirmed breakouts and stop placement on false signals

## Discovery Summary

N013 and N028 both highlight that a valid upside breakout requires heavy volume, while a light-volume breakout followed by a heavy-volume decline signals a bull trap. R052 offers additional confirmation filters such as close beyond resistance and percentage penetration. Together, they imply that a trader should only act on breakouts that meet multiple filters, and if a false breakout occurs, the negative volume combination becomes an exit trigger.

## Trading Implication

Enter longs only when a breakout closes beyond resistance on above-average volume; if the breakout occurred on light volume and price subsequently closes back below the breakout level on heavy volume, exit immediately to avoid the bull trap.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
