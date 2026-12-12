---
type: insight
date: 2026-12-11
actionability: 3
connection_type: adds_condition
domains: [market_structure, oscillator_indicators, trading_rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Secondary trends filter oscillator entries in strong primary trends

## Discovery Summary

EN041's oscillator rule assumes the oversold/overbought reading occurs within a trending market, but C366 defines those setups as secondary trends running against the primary trend. In strong primary trends, oscillators can remain overbought/oversold and give false counter-trend signals, so the secondary-trend context is a necessary filter. The McClellan Oscillator adds breadth confirmation that the pullback is a market-wide secondary move rather than a short-term noise wiggle.

## Trading Implication

In an uptrend, take EN041 buy signals only after a confirmed secondary correction (roughly three weeks or more), and do not treat overbought readings in a strong uptrend as sell signals; use McClellan breadth to confirm the correction is broad enough.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 3/5
