---
type: insight
date: 2026-12-22
actionability: 3
connection_type: adds_condition
domains: [concepts, indicators, risk guidelines, trading rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Breadth Filter for Oscillator Counter-Trend Entries

## Discovery Summary

EN041's rule to buy oversold in an uptrend aligns with buying during secondary trends (C366), but in strong trends oscillators lie, leading to premature entries. The McClellan Oscillator (N186) measures market breadth, which can confirm the health of the primary trend. By requiring the McClellan Oscillator to not be in extreme overbought territory (or to be turning up from oversold) before taking a counter-trend buy, traders can filter out false signals from EN041. This adds a condition to the oscillator strategy, reducing risk in counter-trend trades.

## Trading Implication

Before buying oversold conditions in an uptrend per EN041, verify that the McClellan Oscillator is not showing extreme overbought breadth (indicating the trend remains strong and the pullback may be shallow) and ideally that it is turning up from oversold, confirming the secondary trend's end.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 3/5
