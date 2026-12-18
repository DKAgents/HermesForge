---
type: insight
date: 2026-12-17
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, trading_rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Breakouts Avoid Bull Traps with Multi-Filter Confirmation

## Discovery Summary

R052-filters-for-confirming-breakouts lists structural filters such as close beyond resistance, percentage penetration, and two-day confirmation, while N013-volume-as-a-filter-for-false-breakouts adds the volume condition: valid upside breakouts need heavy volume. N028-bull-trap-false-upside-breakout then defines the negative sequence—a light-volume upside breakout followed by a heavy-volume decline—as confirmation that the breakout is false. Combined, these notes turn a simple breakout into a multi-condition entry rule and identify the exact sequence that invalidates it.

## Trading Implication

Traders should wait for a close beyond resistance on heavy volume before entering; if a breakout occurs on light volume and is followed by a heavy-volume decline, treat it as a bull trap and exit longs or avoid initiating positions.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
