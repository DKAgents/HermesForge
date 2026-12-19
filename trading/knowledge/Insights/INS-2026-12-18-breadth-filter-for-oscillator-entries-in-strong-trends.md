---
type: insight
date: 2026-12-18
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
# Breadth Filter for Oscillator Entries in Strong Trends

## Discovery Summary

EN041's rule to buy oversold in an uptrend assumes mean-reversion that fails in strong trends where oscillators stay overbought. C366 explains that secondary trends are the counter-trend moves where such entries should be taken, but only if they are genuine corrections. N186's McClellan Oscillator provides a breadth check: if the market is oversold on price but breadth is still strong (McClellan not deeply negative), the secondary trend may be too shallow to offer a good risk/reward. Thus, the connection adds a breadth confirmation condition to EN041.

## Trading Implication

Before taking an oversold buy signal in an uptrend, verify that the McClellan Oscillator also shows a meaningful negative reading (or at least not extremely positive) to confirm the correction has breadth. Skip the entry if the price oscillator is oversold but breadth remains robust, as this indicates a strong trend that may continue without a proper secondary pullback.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 4/5
