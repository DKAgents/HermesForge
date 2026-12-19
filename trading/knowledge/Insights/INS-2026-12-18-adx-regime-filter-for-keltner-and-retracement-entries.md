---
type: insight
date: 2026-12-18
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
# ADX Regime Filter for Keltner and Retracement Entries

## Discovery Summary

E036-ADX-Based Indicator Selection says MA-based indicators are preferred when ADX is rising, and oscillators when ADX is falling. N190-Keltner-Channels is an MA-based volatility envelope, so its breakouts and pullback signals are only reliable in rising-ADX regimes. C050-Secondary-Trend-Retracement-Range adds that corrections commonly retrace to roughly 50% of the prior move, giving a specific entry zone that aligns with Keltner support in trending markets. Thus ADX acts as a regime filter: only trade Keltner/retracement setups when ADX is rising.

## Trading Implication

Before taking a Keltner channel breakout or a 50% retracement entry in the direction of the primary trend, confirm ADX is rising; if ADX is falling, avoid MA-based signals and switch to oscillators.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5
