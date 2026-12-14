---
type: insight
date: 2026-12-07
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
# ADX regime filter for Keltner Channel signals

## Discovery Summary

E036-ADX-Based Indicator Selection says moving-average-based indicators are preferred when ADX is rising, and oscillators are preferred when ADX is falling. Keltner Channels are built on an EMA and ATR, making them a moving-average-based indicator. Therefore, ADX acts as a regime filter: Keltner Channel trend/breakout signals are more reliable when ADX is rising, and should be avoided when ADX is falling. Secondary Trend Retracement Range adds that in a trending market, pullbacks often retrace about 50% of the prior move, which can align with a move back to the Keltner middle band (EMA).

## Trading Implication

Before acting on Keltner Channel signals, check ADX: only take breakouts or pullback-to-EMA entries when ADX is rising; when ADX is falling, switch to oscillator-based mean-reversion strategies.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
