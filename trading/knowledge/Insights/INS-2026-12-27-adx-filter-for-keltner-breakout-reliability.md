---
type: insight
date: 2026-12-27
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
# ADX Filter for Keltner Breakout Reliability

## Discovery Summary

The ADX-Based Indicator Selection note states that rising ADX favors moving average-based indicators, while falling ADX favors oscillators. Keltner Channels are built on an exponential moving average and ATR-based bands, making them a MA-based indicator. Therefore, ADX rising is a condition that validates Keltner Channel breakouts as trend signals, whereas in a falling ADX (ranging) regime, Keltner signals are less reliable. The Secondary Trend Retracement Range (1/3 to 2/3) can further refine profit targets for such breakouts within a primary trend.

## Trading Implication

Before trading a Keltner Channel breakout, check that ADX is rising (or above a threshold) to confirm a trending regime; if ADX is falling, defer to oscillators and avoid Keltner-based entries. Use the 33-67% retracement range as potential target zones when riding the secondary correction.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
