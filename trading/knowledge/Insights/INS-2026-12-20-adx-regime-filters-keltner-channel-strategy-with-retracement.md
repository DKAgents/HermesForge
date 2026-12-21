---
type: insight
date: 2026-12-20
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
# ADX Regime Filters Keltner Channel Strategy with Retracement Entries

## Discovery Summary

ADX-Based Indicator Selection states that rising ADX favors moving-average-based indicators, and Keltner Channels are explicitly MA-based (EMA + ATR). Therefore, when ADX is rising, Keltner Channel breakouts are more reliable; when ADX is falling, oscillators should be preferred and the bands are better used as mean-reversion boundaries. Secondary Trend Retracement Range adds a 1/3-to-2/3 retracement zone, giving a precise entry area for trend-continuation trades within an ADX-rising regime.

## Trading Implication

Before acting on Keltner Channel signals, check the ADX slope: take breakouts only when ADX is rising, and when ADX is falling fade band touches. Combine this with a pullback to the 33–66% retracement of the prior trend for higher-probability entries in the direction of the primary trend.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
