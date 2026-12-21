---
type: insight
date: 2026-12-19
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
# Pivot entries need P&F trailing stops because exits matter

## Discovery Summary

EN071 Pivot Point Buy Signal Rules defines an entry buy stop and an initial protective sell stop below the current day's low, but it does not explain how to manage the trade afterward. RG023 P&F Trailing Stop Adjustment supplies the missing exit management: as the trend continues and repeat buy signals appear, raise the protective stop to just below the latest o column. This operationalizes Murphy's quote in C245 Stop Order that stops are strongly recommended to limit losses and protect profits, reinforcing his broader insight that exits matter more than entries.

## Trading Implication

After a pivot-point buy stop is elected, place the initial protective sell stop below today's low, then trail that stop upward to just below the latest P&F o column as the uptrend extends instead of leaving the initial stop static.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[RG023-pf-trailing-stop-adjustment|P&F Trailing Stop Adjustment]]
- [[C245-stop-order|Stop Order]]
- [[EN071-pivot-point-buy-signal-rules|Pivot Point Buy Signal Rules]]
