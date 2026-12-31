---
type: insight
date: 2026-12-30
actionability: 4
connection_type: confirms_risk_rule
domains: [position_sizing, price_gaps, risk_management, support_resistance, trend_analysis]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Old support plus gaps creates short entry and risk sizing

## Discovery Summary

C065 (Murphy p.83) says violated support in a downtrend becomes resistance on bounces, while EN069 says in a bear move one can sell a rally into a gap with a stop above the gap. Together, a downside gap left at or near a broken support level defines a precise short-entry resistance zone and a stop level above it. The distance from entry to stop is the per-share risk, so the trader can size the position from that distance, confirming that S/R sets stop distance and position size.

## Trading Implication

In a downtrend, after support breaks and leaves a downside gap, wait for a bounce into the gap at the old support zone, enter short, place the stop above the gap/resistance, and size the position based on that stop distance.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
