---
type: insight
date: 2026-12-02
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
# ADX Regime Filters Keltner Channel Breakouts

## Discovery Summary

When ADX is rising, moving average-based indicators like Keltner Channels are preferred (E036). Keltner Channels are based on EMA and ATR, making them trend-following. Combined with secondary trend retracement ranges (C050), traders can anticipate pullbacks of 1/3 to 2/3 of the prior move as potential entry zones within a confirmed trend.

## Trading Implication

Only take Keltner Channel breakouts when ADX is rising, and use the 33-66% retracement zone for entry on pullbacks to improve risk-reward.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
