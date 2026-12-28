---
type: insight
date: 2026-12-27
actionability: 4
connection_type: reveals_sequence
domains: [indicators, intermarket analysis, position trading, trading rules]
sources: ["N039-double-crossover-method-10-and-50-day-combination-for-stocks", "EN028-10-and-50-day-moving-average-crossover"]
seed_id: commodity_inflation_stock
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Intermarket 10/50 crossovers lead stock signals

## Discovery Summary

N039 and EN028 define the 10/50-day moving average crossover as a standalone stock signal, but Murphy's intermarket chain (commodities → bonds → stocks) implies the same crossover sequence should appear first in commodities, then bonds, then stocks. Therefore a stock 10/50 crossover can be treated as a lagging confirmation rather than an initial trigger when the earlier intermarket crossovers have already aligned. This adds a lead-lag filter to the otherwise basic double crossover rule.

## Trading Implication

When a stock 10/50 buy or sell signal fires, require the commodity and bond 10/50 crossovers to have already moved in the expected direction; if they contradict or have not yet confirmed, delay or reduce the position. Use this filter for position-trading timeframes.

## Supporting Notes

- [[N039-double-crossover-method-10-and-50-day-combination-for-stocks]]
- [[EN028-10-and-50-day-moving-average-crossover]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5
