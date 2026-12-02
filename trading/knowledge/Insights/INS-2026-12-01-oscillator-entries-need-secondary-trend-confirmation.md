---
type: insight
date: 2026-12-01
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
# Oscillator entries need secondary trend confirmation

## Discovery Summary

EN041-oscillator-entry-strategy-in-trending-markets instructs buying oversold conditions in an uptrend, but in strong trends oscillators can remain overbought for extended periods, making oversold signals rare or unreliable. C366-secondary-trends clarifies that pullbacks (secondary trends) are the natural counter-trend moves within a primary trend. Combining these, the oscillator entry should only be acted upon when the pullback is confirmed as a secondary trend, not a trend reversal, and when the primary trend is still intact. The McClellan oscillator (N186) can be one such oscillator, but its signals need this secondary-trend filter to avoid false entries in strong trends.

## Trading Implication

Before entering on an oscillator oversold/overbought signal, verify that the current pullback is a secondary trend (e.g., price holds above a key moving average for an uptrend) and that the primary trend direction is unchanged. This filter prevents premature entries when oscillators 'lie' in powerful trends.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 4/5
