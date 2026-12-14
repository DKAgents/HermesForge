---
type: insight
date: 2026-12-09
actionability: 3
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
# Oscillator entries fail in strong trends; filter by secondary trend presence

## Discovery Summary

EN041's oscillator entry strategy (buy oversold in uptrend, sell overbought in downtrend) assumes that the primary trend will produce regular counter-trend pullbacks. However, in strong primary trends, oscillators like the McClellan Oscillator (N186) can remain in overbought/oversold territory for extended periods, so the entry signals either never appear or fire late. C366 defines secondary trends as the counter-trend moves that this strategy aims to exploit, but in a strong trend these secondary corrections are shallow or absent. Therefore, the strategy's edge disappears exactly when the trend is strongest, implying that traders must verify a secondary trend is actually developing before using oscillator entries.

## Trading Implication

Before entering on an oscillator signal per EN041, confirm that the primary trend is not in a strong, non-corrective phase—e.g., check that the McClellan Oscillator has recently left overbought/oversold territory or that a clear secondary trend pullback has occurred. If the oscillator stays pinned at extremes, skip the trade and wait for a genuine secondary trend setup.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**creates_filter** — Actionability score: 3/5

## Related Notes
- [[EN041-oscillator-entry-strategy-in-trending-markets|Oscillator Entry Strategy in Trending Markets]]
