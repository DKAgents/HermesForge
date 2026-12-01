---
type: insight
date: 2026-11-30
actionability: 4
connection_type: creates_filter
domains: [concepts, indicators, rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Secondary Trends Time Oscillator Entries with Primary Trend

## Discovery Summary

EN041-oscillator-entry-strategy-in-trending-markets says to buy oversold conditions only in uptrends and sell overbought conditions only in downtrends. C366-secondary-trends explains that these oversold/overbought extremes are actually secondary corrections/rallies against the primary trend. The McClellan Oscillator (N186) provides a concrete breadth-based overbought/oversold reading, so its extreme readings should be filtered by the primary trend: act only when the extreme aligns with the primary trend, not as a standalone counter-trend signal.

## Trading Implication

In a primary uptrend, use McClellan Oscillator oversold readings (or a bullish zero-line cross) as buy entries during secondary declines; in a primary downtrend, use overbought readings (or bearish zero-line cross) as short entries during secondary rallies. Do not fade overbought/oversold readings that run against the primary trend.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**creates_filter** — Actionability score: 4/5
