---
type: insight
date: 2027-01-01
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
# ADX Regime Filter for Keltner Pullback Trades

## Discovery Summary

ADX-Based Indicator Selection states that MA-based indicators are preferred when ADX is rising and oscillators are preferred when ADX is falling. Keltner Channels are an EMA/ATR envelope, so their signals belong to the MA-based class and should be filtered by ADX regime. Secondary Trend Retracement Range adds a confluent entry zone: in an ADX-confirmed trend, secondary pullbacks tend to retrace 1/3 to 2/3 of the prior trend movement, commonly near 50%, which can align with Keltner support.

## Trading Implication

Trade Keltner/MA-based pullback entries only when ADX is rising/strong, and look for longs at Keltner support after a ~50% retracement of the prior trend movement in an uptrend. When ADX is falling, abandon Keltner/MA crossover signals and use oscillators instead.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5
