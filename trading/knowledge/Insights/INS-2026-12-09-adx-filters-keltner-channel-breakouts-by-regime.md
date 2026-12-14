---
type: insight
date: 2026-12-09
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
# ADX Filters Keltner Channel Breakouts by Regime

## Discovery Summary

E036 ADX-Based Indicator Selection states that rising ADX favors moving-average-based indicators, and Keltner Channels are built on an EMA with ATR bands, so they belong to that class. Therefore ADX acts as a regime filter: Keltner breakout and trend-following signals are only reliable when ADX is rising. When ADX is falling, Keltner extremes are more likely to be range boundaries, so oscillators should be preferred. C050 Secondary Trend Retracement Range adds that once a trend is ADX-confirmed, pullbacks of one-third to two-thirds of the prior move are normal continuation zones.

## Trading Implication

Take Keltner channel breakouts or trend-direction signals only when ADX is rising; when ADX is falling, fade channel extremes or switch to oscillator-based signals instead.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
