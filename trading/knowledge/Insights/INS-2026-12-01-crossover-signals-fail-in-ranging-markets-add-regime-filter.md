---
type: insight
date: 2026-12-01
actionability: 3
connection_type: adds_condition
domains: [concepts, indicators, rules]
sources: ["C128-moving-averages-as-oscillators-via-double-crossover", "R323-triple-crossover-method-moving-averages", "N037-triple-crossover-method-4-9-18-day-moving-average"]
seed_id: pattern_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Crossover Signals Fail in Ranging Markets - Add Regime Filter

## Discovery Summary

The triple crossover method (R323) and the 4-9-18 day variant (N037) are trend-following systems that generate buy/sell signals on moving average crosses. In volatile or ranging markets, repeated crossings cause whipsaw losses, as the oscillator-like double crossover (C128) also suffers from choppy signals. The notes do not mention regime filters, but the implicit edge condition is that these methods only work in sustained trends, requiring a market regime filter (e.g., ADX, trend slope) to avoid losses.

## Trading Implication

Before acting on any triple crossover signal, confirm the market is in a trending regime (e.g., ADX above 25 or price above a long-term MA) and filter out signals during sideways/volatile conditions.

## Supporting Notes

- [[C128-moving-averages-as-oscillators-via-double-crossover]]
- [[R323-triple-crossover-method-moving-averages]]
- [[N037-triple-crossover-method-4-9-18-day-moving-average]]

## Connection Type

**adds_condition** — Actionability score: 3/5
