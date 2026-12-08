---
type: insight
date: 2026-12-07
actionability: 3
connection_type: adds_condition
domains: [indicators, patterns, rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Breadth-Gated Oscillator Entries in Secondary Trends

## Discovery Summary

EN041's strategy of buying oversold conditions in an uptrend assumes that meaningful pullbacks (secondary trends per C366) produce oscillator dips. However, in very strong trends, momentum oscillators can remain overbought for extended periods, generating few oversold signals. The McClellan oscillator, as a breadth measure, offers a complementary filter: requiring it to also dip to oversold confirms that the momentum reading reflects genuine market-wide weakness during a secondary correction, not a mere index-level whipsaw.

## Trading Implication

Before acting on an EN041 oversold buy signal in an uptrend, check that the McClellan oscillator is also in oversold territory (or below its zero line) to confirm breadth participation, thereby improving entry timing and reducing false signals in strong trends.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 3/5
