---
type: insight
date: 2026-12-29
actionability: 3
connection_type: confirms_risk_rule
domains: [concepts, indicators, trading_rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Use Secondary Trend Pullbacks for Oscillator Entries with Primary Trend

## Discovery Summary

C366-secondary-trends describes intermediate counter-trend moves, which are precisely the pullbacks/rallies that create overbought/oversold oscillator readings. EN041-oscillator-entry-strategy-in-trending-markets instructs buying oversold conditions only in uptrends and selling overbought conditions only in downtrends, so these counter-trend moves become entries with the primary trend, not reversal trades. The McClellan Oscillator (N186) can provide one such breadth-based overbought/oversold gauge, but because oscillators can stay stretched in strong trends, the primary trend direction is the necessary risk filter.

## Trading Implication

Wait for a secondary pullback to produce an oversold oscillator/breadth reading in an uptrend and buy; wait for a secondary rally to produce an overbought reading in a downtrend and sell short. Do not fade those readings against the primary trend.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**confirms_risk_rule** — Actionability score: 3/5
