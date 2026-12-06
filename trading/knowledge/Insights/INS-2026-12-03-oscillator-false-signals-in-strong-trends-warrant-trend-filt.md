---
type: insight
date: 2026-12-03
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
# Oscillator false signals in strong trends warrant trend filter

## Discovery Summary

EN041's oscillator entry strategy buys oversold conditions in uptrends and sells overbought in downtrends, but N186's McClellan oscillator can stay at extreme readings during strong primary trends, making such signals rare or unreliable. C366 indicates secondary trends are counter-trend moves, which are precisely the entries EN041 targets—yet in strong trends, these corrections may be shallow or absent. Therefore, a condition must be added: only act on oscillator signals when the primary trend is not overly strong, as gauged by the McClellan oscillator avoiding extreme overbought/oversold zones.

## Trading Implication

Before taking an oscillator-based counter-trend entry, check the McClellan oscillator's level—if it's at an extreme (e.g., above +100 or below -100), skip the signal or reduce position size to respect risk limits on counter-trend trades.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 3/5

## Related Notes
- [[EN041-oscillator-entry-strategy-in-trending-markets|Oscillator Entry Strategy in Trending Markets]]
