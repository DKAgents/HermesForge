---
type: insight
date: 2026-12-29
actionability: 4
connection_type: reveals_sequence
domains: [concepts, risk-guidelines, rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Pivot Entry, P&F Trail: Exits Matter

## Discovery Summary

EN071 'Pivot Point Buy Signal Rules' gives the entry trigger but immediately pairs it with protective stops (below the current day's low or under today's open). C245 quotes Murphy that stop prices should limit losses and protect profits, emphasizing that the exit is the critical risk decision. RG023 'P&F Trailing Stop Adjustment' then adds the follow-on rule: once the trend continues and repeat buy signals appear, raise the stop to just below the latest o column. The sequence is therefore entry, initial stop, then trailed stop, making stop placement the core of trade performance.

## Trading Implication

After a pivot-point buy stop is elected, place the initial protective stop exactly as EN071 specifies, and as the uptrend produces additional buy signals, trail the stop up to just below the latest P&F o column rather than holding a static stop. Focus on managing the exit/stops, not on optimizing the entry trigger.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5
