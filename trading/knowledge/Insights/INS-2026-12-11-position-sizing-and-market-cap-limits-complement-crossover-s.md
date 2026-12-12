---
type: insight
date: 2026-12-11
actionability: 5
connection_type: resolves_conflict
domains: [edge-conditions, indicators, position-sizing, risk-guidelines, rules]
sources: ["N039-double-crossover-method-10-and-50-day-combination-for-stocks", "E020-double-crossover-reduces-whipsaws-vs-single-average", "EN028-10-and-50-day-moving-average-crossover"]
seed_id: diversification_position_limit
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Position Sizing and Market Cap Limits Complement Crossover Signals

## Discovery Summary

The 10/50 crossover rules (N039, EN028) generate intermediate-term trend signals, while E020 notes the method reduces whipsaws but still lags. HermesForge's 1% position sizing controls per-trade risk, whereas Murphy's 10-15% per-market limit caps aggregate exposure when multiple signals accumulate in the same market. These rules operate at different levels and do not conflict; combined, they turn the crossover into a bounded-risk system.

## Trading Implication

Use the 10/50 crossover as the entry trigger, size each new trade at 1% account risk, and stop adding to any market once total exposure reaches 10-15% of equity.

## Supporting Notes

- [[N039-double-crossover-method-10-and-50-day-combination-for-stocks]]
- [[E020-double-crossover-reduces-whipsaws-vs-single-average]]
- [[EN028-10-and-50-day-moving-average-crossover]]

## Connection Type

**resolves_conflict** — Actionability score: 5/5
