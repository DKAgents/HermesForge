---
type: insight
date: 2026-12-23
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
# Exits drive profits; use P&F trailing stops after pivot entries

## Discovery Summary

Murphy's principle that exits matter more than entries is operationalized by RG023's P&F trailing stop adjustment, which gives a concrete method for raising stops in uptrends. EN071's pivot point rules specify an initial protective stop under today's low but lack a trailing mechanism. Combining them reveals a sequence: enter on the pivot signal, then apply RG023's trailing stop technique to manage the exit, ensuring profits are protected as the trend progresses.

## Trading Implication

After a pivot point buy signal is triggered, set the initial protective stop under today's low, then as the trend continues, trail the stop upward to just below the latest o column (per RG023) to lock in gains while staying in the position.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[RG023-pf-trailing-stop-adjustment|P&F Trailing Stop Adjustment]]
- [[EN071-pivot-point-buy-signal-rules|Pivot Point Buy Signal Rules]]
