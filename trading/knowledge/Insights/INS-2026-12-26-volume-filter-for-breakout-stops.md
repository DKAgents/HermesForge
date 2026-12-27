---
type: insight
date: 2026-12-26
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, risk guidelines, trading rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume Filter for Breakout Stops

## Discovery Summary

N013-volume-as-a-filter-for-false-breakouts and N028-bull-trap-false-upside-breakout both identify the same negative chart combination: a breakout on light volume followed by a decline on heavy volume signals a false breakout. R052-filters-for-confirming-breakouts provides additional confirmation filters (close beyond peak, percentage penetration) but does not address stop placement. The actionable connection is that volume acts as a condition on breakout validity, which directly informs where stops should be placed: once a light-volume breakout fails and heavy-volume decline confirms, a trader should exit or tighten stops to avoid the bull trap.

## Trading Implication

When entering a breakout, require volume confirmation; if the breakout is on light volume, place a tighter stop or wait for a heavy-volume decline as a definitive exit signal, as it confirms the false breakout.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
