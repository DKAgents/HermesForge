---
type: insight
date: 2026-12-30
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
# ADX filter for Keltner signals with retracement entries

## Discovery Summary

E036-ADX-Based Indicator Selection states that when ADX is rising, moving-average-based indicators are preferred; Keltner Channels are MA/ATR-based envelopes. Therefore ADX regime acts as a filter for Keltner Channel trend and breakout signals. C050-Secondary Trend Retracement Range adds that in an ADX-validated primary trend, corrections often retrace one-third to two-thirds of the prior move, typically near 50%, providing a concrete entry zone.

## Trading Implication

Take Keltner Channel signals only in the direction of the primary trend when ADX is rising and price is within a 33–67% retracement of the prior move. When ADX is falling, avoid Keltner/MA-based signals and switch to oscillators.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5
