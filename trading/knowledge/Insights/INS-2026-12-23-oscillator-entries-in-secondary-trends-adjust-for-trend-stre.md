---
type: insight
date: 2026-12-23
actionability: 3
connection_type: adds_condition
domains: [concepts, indicators, rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Oscillator entries in secondary trends: adjust for trend strength

## Discovery Summary

Secondary trends (C366) define counter-trend moves as temporary corrections within a primary trend. EN041's oscillator entry strategy (buy oversold in uptrend, sell overbought in downtrend) is designed to exploit these corrections. However, the McClellan oscillator (N186), as a breadth oscillator, can remain overbought or oversold for extended periods during strong trends, so the traditional extreme thresholds may not be reached. Therefore, the entry rule must be conditioned on trend strength: in a robust uptrend, waiting for a deep oversold reading may cause missed entries; using the zero-line crossover alternative becomes a more reliable signal.

## Trading Implication

In a strong primary uptrend, use a bullish zero-line crossover of the McClellan oscillator (or another momentum oscillator) as the entry trigger instead of waiting for an oversold reading, and always confirm the primary trend direction before taking a counter-trend trade.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 3/5

## Related Notes
- [[EN041-oscillator-entry-strategy-in-trending-markets|Oscillator Entry Strategy in Trending Markets]]
