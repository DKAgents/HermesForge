---
type: insight
date: 2026-11-28
actionability: 4
connection_type: resolves_conflict
domains: [concepts, edge-conditions, indicators]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX Regime Filters Keltner Breakouts vs Retracement Fades

## Discovery Summary

E036 ADX-Based Indicator Selection says rising ADX favors trend-following indicators and falling ADX favors oscillators. N190 Keltner Channels are a trend-following volatility breakout tool, while C050 Secondary Trend Retracement Range defines mean-reversion levels (one-third to two-thirds, typically 50%). Thus ADX regime resolves the conflict between breakout and counter-trend trading: use Keltner breakouts when ADX is rising, and fade into retracement levels when ADX is falling.

## Trading Implication

Before entering, check ADX direction: if ADX is rising, take Keltner channel breakouts; if ADX is falling, place limit orders at the 50% retracement of the prior move instead of chasing breakouts.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**resolves_conflict** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
