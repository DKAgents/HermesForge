---
type: insight
date: 2026-12-06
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
# Combine Volume and Price Filters to Avoid Bull Traps

## Discovery Summary

N013 and N028 both highlight that a valid upside breakout requires heavy volume, while a false breakout (bull trap) often occurs on light volume and is confirmed by a subsequent decline on heavy volume. R052 provides complementary price-based filters such as close beyond resistance, percentage penetration, and two-day closes. Together, these rules create a multi-condition confirmation framework: require both heavy volume and price confirmation to reduce the risk of entering a bull trap.

## Trading Implication

Before taking a breakout, verify it meets at least one price filter from R052 (e.g., close beyond resistance) AND is accompanied by above-average volume; if volume is light, treat the breakout as suspect and avoid entry or place stops just below the breakout level.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
