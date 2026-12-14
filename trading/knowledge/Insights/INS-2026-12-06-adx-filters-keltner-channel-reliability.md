---
type: insight
date: 2026-12-06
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
# ADX filters Keltner channel reliability

## Discovery Summary

When ADX is rising (trending market), moving average-based indicators like Keltner Channels are preferred (E036). Keltner Channels use an EMA and ATR to define bands, making them trend-following. In a trending regime, breakouts from Keltner bands are more reliable. Additionally, Dow's secondary trend retracement range (C050) suggests pullbacks typically retrace 1/3 to 2/3 of the prior move, so combining this with Keltner channels allows traders to anticipate entry points during pullbacks within a confirmed trend.

## Trading Implication

Traders should use rising ADX (trending regime) to validate Keltner channel breakout signals and look for entries near the 1/3–2/3 retracement of the prior move, rather than taking signals when ADX is falling (ranging regime). This creates a dual filter for higher-probability trades.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
