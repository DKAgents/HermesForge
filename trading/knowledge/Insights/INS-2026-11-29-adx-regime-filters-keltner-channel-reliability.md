---
type: insight
date: 2026-11-29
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
# ADX Regime Filters Keltner Channel Reliability

## Discovery Summary

E036 ADX-Based Indicator Selection states that moving average-based indicators are preferred when ADX is rising (trending market). N190 Keltner Channels are built on an exponential moving average and ATR, making them a moving-average-based indicator. Therefore, ADX regime detection acts as a filter: Keltner Channel signals are only reliable when ADX is rising. C050 Secondary Trend Retracement Range complements this by noting that pullbacks in trends typically retrace one-third to two-thirds (commonly 50%), giving a target zone for entries on Keltner band touches.

## Trading Implication

Take Keltner Channel breakout or band-touch signals only when ADX is rising; when ADX is falling, avoid them and use oscillators. In trending conditions, use Keltner band touches to enter on pullbacks expected to retrace one-third to two-thirds of the prior move, with 50% as the most likely level.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
