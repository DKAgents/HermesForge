---
type: insight
date: 2026-12-24
actionability: 3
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
# ADX Regime Filter Gates Keltner and MA Crossover Reliability

## Discovery Summary

ADX-Based Indicator Selection states that rising ADX favors moving-average indicators while falling ADX favors oscillators. Keltner Channels are MA/EMA-based tools, so their breakout signals are only reliable in confirmed trending regimes. In such trending regimes, Secondary Trend Retracement Range (Dow: one-third to two-thirds, commonly 50%) defines normal pullback depth, meaning Keltner band tests that align with these retracement levels can be used as higher-probability continuation entries. Taken together, ADX acts as a regime gate that tells a trader when Keltner/MA signals deserve weight and when they should be ignored in favor of oscillators.

## Trading Implication

Trade Keltner Channel breakouts or pullback entries only when ADX is rising; when ADX is falling, disregard MA-based signals and switch to oscillator-based strategies. In trending conditions, treat Keltner-tagged pullbacks within the one-third to two-thirds retracement range as continuation opportunities.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 3/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
