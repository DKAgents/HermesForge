---
type: insight
date: 2026-12-19
actionability: 4
connection_type: creates_filter
domains: [concepts, indicators, trading rules]
sources: ["N039-double-crossover-method-10-and-50-day-combination-for-stocks", "EN028-10-and-50-day-moving-average-crossover"]
seed_id: commodity_inflation_stock
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Intermarket Chain Filters 10/50 Crossover Signals

## Discovery Summary

N039 and EN028 both define the 10/50-day moving-average crossover as a buy/sell signal for intermediate-term stock trends. Murphy's intermarket chain (commodities → bonds → stocks) supplies the directional backdrop for position trading. The crossover becomes the stock-leg timing trigger, and the intermarket chain filters which crossover signals are valid.

## Trading Implication

Before taking a 10/50 crossover signal on a stock index, confirm the commodities-to-bonds-to-stocks sequence is aligned in the same direction; trade long only on bullish intermarket alignment and short only on bearish alignment.

## Supporting Notes

- [[N039-double-crossover-method-10-and-50-day-combination-for-stocks]]
- [[EN028-10-and-50-day-moving-average-crossover]]

## Connection Type

**creates_filter** — Actionability score: 4/5
