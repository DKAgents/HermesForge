---
type: insight
date: 2026-12-14
actionability: 4
connection_type: creates_filter
domains: [concepts, indicators, rules]
sources: ["C050-secondary-trend-retracement-range", "EN068-4060-retracement-zones-for-timing-entries", "N085-fibonacci-percentage-retracements-38-50-62"]
seed_id: swing_low_entry_filter
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: Murphy - Technical Analysis of the Financial Markets
---
# Combine Dow, Murphy, Fibonacci for pullback entry zone

## Discovery Summary

C050-secondary-trend-retracement-range says Dow secondary corrections retrace one-third to two-thirds, with 50% most common. EN068-4060-retracement-zones-for-timing-entries narrows this to 40-60% as the ideal entry zone, while N085-fibonacci-percentage-retracements-38-50-62 provides boundaries at 38% and 62% (strong vs weak trends). Together they define a high-probability pullback entry filter: wait for a 38-62% retracement, prefer the 40-60% zone, and treat 50% as the ideal midpoint.

## Trading Implication

In an uptrend, delay long entries until the pullback has retraced at least 38-40% of the prior advance; add around 50%, and exit/re-evaluate if price exceeds 62% or two-thirds to avoid mistaking a reversal for a pullback.

## Supporting Notes

- [[C050-secondary-trend-retracement-range]]
- [[EN068-4060-retracement-zones-for-timing-entries]]
- [[N085-fibonacci-percentage-retracements-38-50-62]]

## Connection Type

**creates_filter** — Actionability score: 4/5
