---
type: insight
date: 2026-12-14
actionability: 4
connection_type: adds_condition
domains: [concepts, edge-conditions, indicators]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX Filter for Keltner Pullback Entries

## Discovery Summary

The ADX-Based Indicator Selection note states that when ADX is rising (trending market), moving average-based indicators are preferred, which directly applies to Keltner Channels (built on EMA and ATR). The Secondary Trend Retracement Range concept from Dow theory defines corrections as retracing one-third to two-thirds of the prior move. Combining these, a trader can use rising ADX to confirm that a Keltner Channel touch during a retracement is a valid trend-continuation entry rather than a reversal, and the retracement range provides a target zone for the pullback.

## Trading Implication

In a rising ADX regime, enter long when price pulls back to the Keltner lower band and the retracement is within 33–66% of the prior up move, using Keltner as the trigger and ADX as the regime filter. Avoid such entries when ADX is falling, as oscillators would be more appropriate.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
