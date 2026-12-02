---
type: insight
date: 2026-12-01
actionability: 4
connection_type: adds_condition
domains: [concepts, edge-conditions, indicators]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX filter for MA-based signals

## Discovery Summary

E036 states that when ADX is rising (trending market), moving average-based indicators are preferred; when falling (ranging), oscillators are preferred. Keltner Channels (N190) are MA-based trend-following tools, so their effectiveness depends on the same regime condition. Dow's secondary retracement range (C050) describes corrections within a primary trend, but ADX confirms whether the trend is strong enough to make MA signals reliable.

## Trading Implication

Traders should check the ADX slope before acting on Keltner Channel breakouts or MA crossovers—only take these signals when ADX is rising, and switch to oscillators when ADX is falling to avoid whipsaws.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**adds_condition** — Actionability score: 4/5
