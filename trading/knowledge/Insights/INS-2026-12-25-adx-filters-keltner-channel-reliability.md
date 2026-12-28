---
type: insight
date: 2026-12-25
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
# ADX Filters Keltner Channel Reliability

## Discovery Summary

E036 (ADX-Based Indicator Selection) explicitly states that when ADX is rising (trending market), MA-based indicators are preferred; when falling, oscillators are preferred. Keltner Channels (N190) are MA-based (EMA plus ATR), so they fall into the 'MA-based' category. This implies that Keltner Channel breakout signals should be traded only when ADX is rising, and ignored when ADX is falling. Additionally, C050 (Secondary Trend Retracement Range) indicates that in a primary trend, secondary corrections retrace 1/3 to 2/3 of the prior move—these pullbacks become valid entry points only when ADX confirms the trend is still intact.

## Trading Implication

Before acting on any Keltner Channel signal, check ADX direction: if rising, take breakouts and use pullback entries; if falling, avoid trend-following signals and switch to oscillator-based strategies.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
