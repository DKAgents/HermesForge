---
type: insight
date: 2026-12-02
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
# Confirm secondary trend before acting on oscillator oversold

## Discovery Summary

The oscillator entry strategy (EN041) suggests buying when oversold in an uptrend, but in strong trends oscillators can remain overbought/oversold for extended periods, giving false signals. The secondary trend concept (C366) defines counter-trend pullbacks lasting 3 weeks to months, providing a temporal filter: only take the oscillator's oversold buy when the pullback aligns with a secondary trend within the primary uptrend. The McClellan oscillator (N186) can gauge breadth for confirmation, but its main role here is to avoid mistaking a primary trend reversal for a temporary pullback.

## Trading Implication

Before entering on an oversold oscillator signal in an uptrend, verify that the current pullback is a secondary trend (duration 3 weeks+) and that the primary trend remains intact; otherwise, skip the signal to avoid counter-trend losses.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**adds_condition** — Actionability score: 3/5

## Related Notes
- [[EN041-oscillator-entry-strategy-in-trending-markets|Oscillator Entry Strategy in Trending Markets]]
