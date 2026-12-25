---
type: insight
date: 2026-12-24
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
# Strong trends invalidate oscillator pullback entries

## Discovery Summary

In strong primary trends, the McClellan Oscillator (N186) can remain in overbought/oversold territory for extended periods, indicating that the secondary trends (C366) are shallow or premature. EN041's rule to buy oversold in an uptrend or sell overbought in a downtrend assumes oscillators revert at pullbacks, but persistent extreme readings in strong trends signal that entering on oscillator extremes alone risks catching a knife. The condition added is that oscillator-based counter-trend entries should only be taken when the McClellan Oscillator confirms a breadth reversal, not merely an extreme reading, aligning with the secondary trend's typical 3-week to several-month duration.

## Trading Implication

Before using EN041 entries, check the McClellan Oscillator: if it has held extreme levels for multiple days without reversal, skip the oscillator signal and wait for price confirmation of a secondary correction (e.g., a clear bounce or higher low) before entering with the primary trend.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 4/5
