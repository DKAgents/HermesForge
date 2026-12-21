---
type: insight
date: 2026-12-18
actionability: 4
connection_type: creates_filter
domains: [position_sizing, price_gaps, risk_management, short_entry_timing, support_resistance]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Gap at broken support sets short entry, stop, and size

## Discovery Summary

C065 says a violated support level flips to resistance in a downtrend. EN069 says a rally into a gap in a bear move is a short entry with a protective stop above the gap. When a breakdown gap forms just below a former support level, the rally into that zone gets two independent S/R reasons to fail, and the distance from entry to the stop above the gap/resistance defines the risk that drives position sizing.

## Trading Implication

In a downtrend, filter short entries for bounces into a level that is both former support and a price gap; short the lower end/into the gap and place the stop above the gap/resistance. Size the position based on that defined stop distance so risk per trade stays controlled.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C336-support-level|Support Level]]
