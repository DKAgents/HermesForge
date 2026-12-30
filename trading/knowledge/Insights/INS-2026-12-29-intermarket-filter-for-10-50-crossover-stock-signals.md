---
type: insight
date: 2026-12-29
actionability: 4
connection_type: creates_filter
domains: [indicators, intermarket_analysis, position_trading, trading_rules]
sources: ["N039-double-crossover-method-10-and-50-day-combination-for-stocks", "EN028-10-and-50-day-moving-average-crossover"]
seed_id: commodity_inflation_stock
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Intermarket filter for 10/50 crossover stock signals

## Discovery Summary

N039 and EN028 both define the 10/50 moving-average crossover as a standalone intermediate-term stock buy/sell trigger. The seed question adds Murphy's intermarket chain (commodities → bonds → stocks), which can act as a leading confirmation filter: for a stock buy, commodities should be weakening and bonds firming; for a stock sell, commodities should be strengthening and bonds weakening. This reduces whipsaw risk in the 10/50 crossover system on position-trading timeframes.

## Trading Implication

Before acting on a 10/50 crossover in stocks, check the intermarket chain and take longs only when commodities trend down and bonds trend up; take shorts on the opposite alignment.

## Supporting Notes

- [[N039-double-crossover-method-10-and-50-day-combination-for-stocks]]
- [[EN028-10-and-50-day-moving-average-crossover]]

## Connection Type

**creates_filter** — Actionability score: 4/5
