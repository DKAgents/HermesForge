---
type: insight
date: 2026-12-26
actionability: 4
connection_type: creates_filter
domains: [edge-conditions, indicators]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX Filters Reliability of MA-Based Indicators

## Discovery Summary

E036 states that when ADX is rising (trending market), moving average-based indicators are preferred, and when ADX is falling (ranging market), oscillators are preferred. Keltner Channels are built on an exponential moving average, making them a moving average-based indicator. Therefore, ADX regime detection provides a filter: only trade Keltner Channel signals when ADX is rising. This non-obvious connection means that in ranging markets (falling ADX), Keltner Channels are less reliable and should be replaced with oscillators.

## Trading Implication

Before taking a Keltner Channel breakout or MA crossover signal, check ADX direction. Only act on these signals when ADX is rising; otherwise, use oscillators like RSI or Stochastics.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5
