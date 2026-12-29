---
type: insight
date: 2026-12-28
actionability: 5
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
# ADX filters Keltner Channel reliability

## Discovery Summary

E036 ADX-Based Indicator Selection states that when ADX is rising (trending market), moving average-based indicators are preferred; when ADX is falling, oscillators are preferred. Keltner Channels (N190) are constructed using an EMA and ATR, making them a moving average-based indicator. Thus, ADX direction directly determines when Keltner Channel breakout signals are trustworthy. Additionally, C050 Secondary Trend Retracement Range (one-third to two-thirds retracement) can be used to anticipate pullback levels within that trending market, providing specific entry zones when ADX confirms the trend.

## Trading Implication

Before acting on Keltner Channel breakouts or MA crossovers, check that ADX is rising; if ADX is falling, switch to oscillator-based signals. In confirmed trends, use the 33-66% retracement levels (especially 50%) as potential entry or add-on points.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 5/5
