---
type: insight
date: 2026-12-04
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
# Oscillator entries need secondary-trend filter in strong trends

## Discovery Summary

EN041's rule to buy oversold in an uptrend assumes the primary trend is intact, but C366 shows secondary trends can last from three weeks to several months and run counter to that primary trend. In strong trends oscillators can stay oversold or overbought for extended periods, so a raw oscillator signal may simply reflect a secondary correction rather than a valid entry. The McClellan oscillator can provide a breadth-based overbought/oversold context, but its signal still needs the secondary-trend filter to avoid entering too early.

## Trading Implication

Before acting on an oversold buy or overbought sell signal, classify the move as a secondary trend within a still-intact primary trend; avoid entries while the counter-primary move is still fresh or unconfirmed.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 3/5
