---
type: insight
date: 2026-12-11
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
# ADX Filter for Keltner Channel Pullback Entries

## Discovery Summary

E036 states that rising ADX favors moving-average-based indicators, and Keltner Channels are built on an EMA plus ATR, so Keltner signals become more reliable when ADX is rising. C050 indicates secondary pullbacks typically retrace one-third to two-thirds of the prior move, commonly near 50%, giving a defined zone to enter with the trend. Combining these, a trader can require rising ADX and a retracement into the Keltner lower band that aligns with the 33%-67% retracement range before taking a long position.

## Trading Implication

Before acting on Keltner Channel signals, check the ADX slope: only take pullback entries at the lower band in an uptrend when ADX is rising and price is within the one-third to two-third retracement zone; when ADX is falling, avoid these signals or switch to oscillator-based tactics.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5
