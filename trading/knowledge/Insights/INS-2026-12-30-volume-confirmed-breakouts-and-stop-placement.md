---
type: insight
date: 2026-12-30
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, risk, rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Breakouts and Stop Placement

## Discovery Summary

The notes N013 and N028 establish that a valid upside breakout requires heavy volume, while a false breakout (bull trap) occurs on light volume and is confirmed by a subsequent decline on heavy volume. R052 provides additional confirmation filters (close beyond resistance, percentage penetration, two-day rule) but does not address stop placement. Combining these, a trader can place stops below the breakout level (or recent swing low) only after volume confirms the breakout; if volume is light, stops should be tighter or the trade avoided until volume confirms. The negative combination of light-volume breakout followed by heavy-volume decline (N028) signals a high-probability reversal, allowing for an immediate stop placement or reversal trade.

## Trading Implication

Before entering a breakout trade, require heavy volume on the breakout day (per N013/R052). Place stops below the breakout level only if volume confirms; if volume is light, either avoid the trade or use a tighter stop and be ready to exit on any heavy-volume decline, which confirms a bull trap.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
