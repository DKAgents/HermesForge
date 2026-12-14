---
type: insight
date: 2026-12-13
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
# ADX filters Keltner channel breakout reliability

## Discovery Summary

E036 ADX-Based Indicator Selection dictates that MA-based indicators are preferred when ADX is rising, while oscillators are preferred when ADX is falling. Keltner Channels are an EMA/ATR-based trend-following envelope, so their breakout signals are only reliable in rising-ADX trending regimes. C050 Secondary Trend Retracement Range adds a practical trigger zone: in an uptrend with rising ADX, a pullback into the Keltner band that retraces roughly one-third to two-thirds of the prior move (often 50%) is a higher-probability continuation entry.

## Trading Implication

Use ADX as a regime filter: trade Keltner band breakouts only when ADX is rising, and treat Keltner touches in falling-ADX markets as range extremes rather than trend signals, or switch to oscillator-based reversion strategies.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
