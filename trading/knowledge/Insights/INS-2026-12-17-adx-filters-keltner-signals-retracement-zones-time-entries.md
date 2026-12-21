---
type: insight
date: 2026-12-17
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
# ADX filters Keltner signals; retracement zones time entries

## Discovery Summary

Keltner Channels are a moving-average-based volatility envelope using EMA and ATR, so per E036's ADX-Based Indicator Selection they should perform best when ADX is rising. C050's Secondary Trend Retracement Range adds entry context: in a primary trend, secondary corrections retrace one-third to two-thirds and most often 50%. Therefore, a Keltner breakout or trend signal is only reliable when ADX confirms a trending regime, and the highest-quality entries occur when price is inside the retracement zone and the trend resumes.

## Trading Implication

Take Keltner Channel signals only when ADX is rising and price is within roughly a 33–66% retracement of the prior move, preferring a 50% retracement; ignore Keltner signals when ADX is falling.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
