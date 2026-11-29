---
type: insight
date: 2026-11-28
actionability: 3
connection_type: adds_condition
domains: [crossover_systems, filtering, market_regime, moving_averages]
sources: ["C128-moving-averages-as-oscillators-via-double-crossover", "R323-triple-crossover-method-moving-averages", "N037-triple-crossover-method-4-9-18-day-moving-average"]
seed_id: pattern_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Crossover systems need regime filter for ranging markets

## Discovery Summary

The triple crossover method (R323, N037 with 4-9-18 day MAs) and the double crossover oscillator (C128) are trend-following systems that generate signals on moving average crossings. In volatile or ranging markets, these crossings produce frequent whipsaws and false signals. To improve performance, traders must add a regime condition—such as a trend-strength filter (e.g., ADX above a threshold) or volatility filter—before acting on crossover signals.

## Trading Implication

Only take crossover signals when the market is confirmed to be trending (e.g., ADX > 25) and avoid signals during sideways or highly volatile conditions.

## Supporting Notes

- [[C128-moving-averages-as-oscillators-via-double-crossover]]
- [[R323-triple-crossover-method-moving-averages]]
- [[N037-triple-crossover-method-4-9-18-day-moving-average]]

## Connection Type

**adds_condition** — Actionability score: 3/5
