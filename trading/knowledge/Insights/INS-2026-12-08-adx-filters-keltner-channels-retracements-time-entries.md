---
type: insight
date: 2026-12-08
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
# ADX filters Keltner Channels; retracements time entries

## Discovery Summary

E036 ADX-Based Indicator Selection says moving-average-based indicators are preferred when ADX is rising, and Keltner Channels (N190) are MA-based because they wrap an EMA with ATR bands. Therefore, rising ADX acts as a regime filter that makes Keltner Channel breakout and trend signals more reliable, while falling ADX favors oscillators instead. C050 Secondary Trend Retracement Range adds that corrections typically retrace one-third to two-thirds of the prior move, commonly 50%, so in an ADX-confirmed trend a pullback toward the Keltner band near the 50% retracement is a stronger continuation entry.

## Trading Implication

Trade Keltner Channel signals only when ADX is rising; in that regime, time entries on secondary pullbacks near the 50% retracement and the relevant Keltner band. When ADX is falling, ignore Keltner Channels and switch to oscillator-based signals.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
