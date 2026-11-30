---
type: insight
date: 2026-11-29
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, trading rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Breakouts to Avoid Bull Traps

## Discovery Summary

The volume filter (N013) states valid upside breakouts need heavy volume, while light-volume breakouts often fail, with a subsequent heavy-volume decline being a negative signal. The bull trap pattern (N028) explicitly describes this as a false breakout near market tops. Rule R052 lists volume as a reliability filter alongside price-based criteria like close beyond resistance. Together, they provide a multi-condition confirmation: require a close beyond resistance (R052) and above-average volume (N013) to validate a breakout; if volume is light but the breakout later reverses on heavy volume, it confirms a bull trap, guiding stop placement.

## Trading Implication

Enter breakouts only on closes beyond resistance with above-average volume; if a breakout occurs on light volume, place a tight stop just below the breakout level and exit immediately if a subsequent decline comes on heavy volume.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
