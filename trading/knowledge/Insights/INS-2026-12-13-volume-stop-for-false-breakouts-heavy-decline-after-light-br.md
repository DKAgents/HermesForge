---
type: insight
date: 2026-12-13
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
# Volume Stop for False Breakouts: Heavy Decline after Light Breakout

## Discovery Summary

N013 establishes that a valid upside breakout needs heavy volume, while a light-volume breakout followed by a heavy-volume decline signals a false breakout. R052 adds confirmation filters (close beyond resistance, percentage penetration, two-day rule, Friday close, volume) to reduce false signals. N028 identifies this exact volume behavior as a bull trap near market highs. Together, they imply an event-driven stop rule: do not treat a light-volume breakout as real, and exit if the subsequent decline comes on heavy volume.

## Trading Implication

After a breakout, wait for heavy-volume confirmation before entering; if you are long and see a light-volume breakout followed by a heavy-volume decline, exit immediately rather than holding for a possible resumption.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
