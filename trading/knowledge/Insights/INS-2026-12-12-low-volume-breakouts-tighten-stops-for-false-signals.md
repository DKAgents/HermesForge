---
type: insight
date: 2026-12-12
actionability: 4
connection_type: creates_filter
domains: [indicators, patterns, rules]
sources: ["N043-flag-and-pennant-summary-characteristics", "R082-breakouts-must-be-accompanied-by-heavy-volume", "N013-volume-as-a-filter-for-false-breakouts"]
seed_id: vol_diverge_stop
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Low-Volume Breakouts: Tighten Stops for False Signals

## Discovery Summary

N043 flags/pennants consolidate on light volume and resume on heavy volume. R082 and N013 both require heavy volume to validate breakouts; light-volume breakouts are likely false. Thus, when a flag or pennant breaks out on light volume, the signal fails the volume filter, indicating a false breakout and the need to adjust stops accordingly.

## Trading Implication

Treat a flag/pennant breakout on light volume as false: avoid new entries and tighten stops to just inside the consolidation or below the breakout level to protect against reversal.

## Supporting Notes

- [[N043-flag-and-pennant-summary-characteristics]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[N013-volume-as-a-filter-for-false-breakouts]]

## Connection Type

**creates_filter** — Actionability score: 4/5
