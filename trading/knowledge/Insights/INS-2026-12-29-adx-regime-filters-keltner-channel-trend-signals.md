---
type: insight
date: 2026-12-29
actionability: 4
connection_type: creates_filter
domains: [edge-conditions, indicators, trend-concepts]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX regime filters Keltner Channel trend signals

## Discovery Summary

ADX-Based Indicator Selection holds that moving-average indicators are preferred when ADX is rising and oscillators when ADX is falling. Keltner Channels, being EMA/ATR-based, are moving-average indicators in that class. Thus ADX regime separates trending environments where Keltner breakouts should be traded from ranging environments where the bands are mean-reversion levels. Secondary Trend Retracement Range adds that in a primary trend pullbacks often retrace 33-66%, so combining a rising ADX with a Keltner-band pullback inside that range gives a high-probability continuation entry.

## Trading Implication

Before acting on a Keltner Channel breakout or moving-average crossover, check ADX: only take trend-following signals when ADX is rising; if ADX is falling, use the channels as oscillator boundaries or switch to oscillators.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5
