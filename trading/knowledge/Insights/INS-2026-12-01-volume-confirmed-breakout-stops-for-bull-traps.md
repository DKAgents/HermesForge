---
type: insight
date: 2026-12-01
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, risk_management, trading_rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Breakout Stops for Bull Traps

## Discovery Summary

N013 and N028 both describe the same negative combination: a light-volume upside breakout followed by a heavy-volume decline signals a false breakout (bull trap). R052 adds confirmation filters (close beyond resistance, percentage penetration, two-day rule) to reduce false signals. Together, they create a conditional stop-placement rule: only treat a breakout as valid if volume confirms (per N013) and R052's filters are met; otherwise, place stops tighter or exit immediately when the heavy-volume decline confirms the trap.

## Trading Implication

After any upside breakout, check volume and R052 filters. If volume is light and a subsequent heavy-volume decline occurs, exit long positions or place stops below the breakout level, as this is a high-probability bull trap.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
