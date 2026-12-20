---
type: insight
date: 2026-12-19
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
# Trade secondary trend oscillators with the primary trend

## Discovery Summary

C366-secondary-trends defines secondary moves as corrections within the primary trend, which is exactly the context needed for EN041-oscillator-entry-strategy-in-trending-markets: buy oversold conditions only in an uptrend and sell overbought only in a downtrend. The McClellan Oscillator (N186) is a breadth oscillator that can identify those temporary oversold/overbought extremes in the broad market. This adds a filter: oscillator signals are reliable only when they occur during a secondary counter-primary move; in a strong primary trend, extended readings should not be faded because the primary trend still dominates.

## Trading Implication

Do not trade oscillator extremes against the primary trend; instead wait for a secondary correction/rally to generate the oscillator extreme, then enter in the direction of the primary trend.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**creates_filter** — Actionability score: 3/5
