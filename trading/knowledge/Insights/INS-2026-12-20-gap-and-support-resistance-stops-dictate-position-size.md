---
type: insight
date: 2026-12-20
actionability: 4
connection_type: adds_condition
domains: [concepts, risk guidelines, rules, trading rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Gap and Support-Resistance Stops Dictate Position Size

## Discovery Summary

C065 explains that violated support in a downtrend becomes resistance on subsequent bounces, while EN069 states that gaps act as support/resistance for timing entries with stops placed beyond the gap. Together, these levels (previous support now resistance, and any gap) define precise stop distances. Since stop distance determines risk per share and thus position size for a given account risk, the trader can systematically size positions by measuring the distance from entry to the stop placed beyond these confluent levels.

## Trading Implication

In a downtrend, wait for a bounce to the prior support-turned-resistance or a gap zone, then short with a stop above the higher of the two levels. Position size = account risk / (stop distance from entry), ensuring consistent risk per trade.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[INS-2026-09-22-s-r-stop-distance-determines-position-size|S/R Stop Distance Determines Position Size]]
- [[INS-2026-08-19-gap-role-reversal-levels-define-precise-stop-placement|Gap + Role-Reversal Levels Define Precise Stop Placement]]
