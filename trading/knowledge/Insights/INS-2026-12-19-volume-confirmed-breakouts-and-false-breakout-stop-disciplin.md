---
type: insight
date: 2026-12-19
actionability: 4
connection_type: reveals_sequence
domains: [indicators, patterns, risk_guidelines, trading_rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Breakouts and False-Breakout Stop Discipline

## Discovery Summary

R052-filters-for-confirming-breakouts lists close, percentage, two-day, Friday, and volume filters to avoid false signals. N013-volume-as-a-filter-for-false-breakouts and N028-bull-trap-false-upside-breakout jointly define the bearish sequence: a breakout on light volume followed by a decline on heavy volume marks a bull trap. This sequence turns an apparent breakout into a false-breakout stop trigger rather than a continuation signal.

## Trading Implication

Do not add longs on a light-volume breakout; if already long, place a protective stop below the breakout level and exit when the breakout is followed by a heavy-volume decline.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5
