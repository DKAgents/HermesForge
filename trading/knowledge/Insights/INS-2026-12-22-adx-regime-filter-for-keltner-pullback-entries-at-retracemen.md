---
type: insight
date: 2026-12-22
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
# ADX Regime Filter for Keltner Pullback Entries at Retracement Levels

## Discovery Summary

E036-ADX-Based Indicator Selection favors moving-average indicators (such as N190-keltner-channels) when ADX is rising. C050-secondary-trend-retracement-range (pages 61–80) states secondary corrections typically retrace 1/3 to 2/3 of the prior move, most commonly 50%. When a stock in a rising-ADX trend pulls back, the confluence of the Keltner lower band and the 50% retracement zone identifies a high-probability trend-resumption entry. This combines regime detection, volatility-based support, and Dow-theory pullback geometry into one filter.

## Trading Implication

In a trending market with rising ADX, enter long only when price pulls back to the Keltner lower band AND is within the 1/3–2/3 retracement of the prior impulse move; place stop below the band.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5
