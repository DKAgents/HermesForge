---
type: insight
date: 2026-12-06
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
# Exits dominate entries: trail pivot-point stops with P&F

## Discovery Summary

Murphy's 'exits matter more than entries' is operationalized by stop placement: C245-stop-order says stop prices are strongly recommended to limit losses and protect profits, while EN071-pivot-point-buy-signal-rules defines an initial protective sell stop below the current day's low once a buy stop is elected. That initial stop is static, but RG023-pf-trailing-stop-adjustment shows how to make the exit dynamic by raising it to just below the latest o column as uptrend buy signals repeat. The trader therefore has a sequence: enter on the pivot rule, protect with the specified stop, then trail with P&F structure.

## Trading Implication

After a pivot-point buy entry, trail the protective sell stop upward to just below the latest P&F o column as the trend continues, rather than leaving the initial stop fixed below the entry-day low.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
