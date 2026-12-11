---
type: insight
date: 2026-12-10
actionability: 4
connection_type: adds_condition
domains: [concepts, indicators, trading rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Strong Trends: Use Zero-Line Crosses, Not Oversold Signals

## Discovery Summary

C366-secondary-trends defines intermediate corrections/rallies against the primary trend, which is the setup EN041 is designed for: buy oversold in an uptrend or sell overbought in a downtrend. However, in strong primary trends oscillators can remain stretched and never reach oversold/overbought, so the overbought/oversold trigger can fail. EN041's alternative zero-line crossing rule supplies the missing filter: in a bullish primary trend, wait for a secondary pullback and buy the oscillator cross back above zero; in a bearish primary trend, sell the cross below zero. This keeps entries aligned with the primary trend and avoids counter-trend trades triggered only by extreme oscillator readings.

## Trading Implication

When using a breadth oscillator like the McClellan Oscillator, ignore oversold/overbought extremes in strong trends; instead wait for a secondary correction/rally and enter on the zero-line crossing in the direction of the primary trend.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 4/5
