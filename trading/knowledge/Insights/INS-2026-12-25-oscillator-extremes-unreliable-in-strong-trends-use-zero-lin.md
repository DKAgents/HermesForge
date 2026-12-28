---
type: insight
date: 2026-12-25
actionability: 4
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
# Oscillator extremes unreliable in strong trends; use zero-line crosses

## Discovery Summary

The oscillator entry strategy (EN041) suggests buying oversold conditions in an uptrend, but the secondary trends concept (C366) indicates that in strong primary trends, counter-trend corrections are brief and shallow, so oscillators may stay overbought/oversold without reaching extreme levels or may give false signals. The McClellan Oscillator (N186) measures breadth, which in strong trends often stays positive, making oversold readings rare and potentially misleading. Therefore, the EN041 rule needs an additional condition: in strong trends, rely on the zero-line crossover in the direction of the primary trend rather than extreme oscillator values.

## Trading Implication

In strong uptrends, do not buy solely on oversold readings; instead wait for the oscillator to cross above its zero line to confirm the end of the secondary correction. Conversely, in strong downtrends, wait for a cross below zero before shorting.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[EN041-oscillator-entry-strategy-in-trending-markets|Oscillator Entry Strategy in Trending Markets]]
