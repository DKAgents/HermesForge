---
type: insight
date: 2026-12-12
actionability: 4
connection_type: creates_filter
domains: [concepts, edge-conditions, indicators]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX Filter for Keltner Channel Breakouts with Retracement Entries

## Discovery Summary

E036-ADX-Based Indicator Selection states that rising ADX indicates trending markets where MA-based indicators (like Keltner Channels, which use an EMA) are preferred. C050-Secondary Trend Retracement Range (from Dow pages 61–80) quantifies pullbacks to one-third to two-thirds of the prior move. Together, when ADX is rising, a trader can use Keltner Channels to identify trend direction and then enter on pullbacks to the 50% retracement level, which is the most common correction point.

## Trading Implication

During rising ADX, wait for Keltner Channel breakout confirmation, then buy pullbacks to the 33–66% retracement zone of the prior move rather than chasing the breakout. Avoid Keltner-based signals entirely when ADX is falling, as oscillators are more appropriate.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
