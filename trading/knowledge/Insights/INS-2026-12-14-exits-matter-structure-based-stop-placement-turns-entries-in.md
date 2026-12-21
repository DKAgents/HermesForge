---
type: insight
date: 2026-12-14
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, pivot-points, point-and-figure, risk-guidelines, rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Exits Matter: Structure-Based Stop Placement Turns Entries into Systems

## Discovery Summary

Murphy's emphasis on exits is operationalized by EN071-pivot-point-buy-signal-rules, which requires a protective sell stop below the current day's low immediately after a buy stop is elected, and by RG023-pf-trailing-stop-adjustment, which trails stops below the latest o column as trends continue. C245-stop-order provides the execution mechanism: stop orders automatically become market orders, ensuring exit discipline. Together they show that entries are only triggers; stop placement and trailing determine whether profits are preserved.

## Trading Implication

Always attach a protective stop to any entry signal, then trail it mechanically after each confirmed continuation signal rather than relying on discretionary exits.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C243-market-order|Market Order]]
- [[C245-stop-order|Stop Order]]
