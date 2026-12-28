---
type: insight
date: 2026-12-23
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
# ADX regime filter activates Keltner channels and retracement entries

## Discovery Summary

E036 ADX-Based Indicator Selection says moving-average-based indicators are preferred when ADX is rising, so N190 Keltner Channels—built on an EMA and ATR—should be treated as reliable only in trending regimes. Once ADX confirms a trend, C050 Secondary Trend Retracement Range (Pages 61–80) provides the entry timing: wait for a one-third to two-thirds retracement, often near 50%, rather than chasing the initial breakout. This links regime detection to both the indicator choice and the pullback entry level.

## Trading Implication

Only take Keltner channel breakout or trend-following signals when ADX is rising; if ADX is falling, stand aside or switch to oscillators. In an ADX-confirmed trend, enter on a retracement toward the 50% area of the prior move rather than at the extremes.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
