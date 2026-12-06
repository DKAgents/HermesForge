---
type: insight
date: 2026-11-28
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk-guidelines, rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Exits Matter: Stop Placement Techniques Across Indicators and Rules

## Discovery Summary

Murphy's principle that exits matter more than entries is validated by the P&F trailing stop (RG023) which shows how to trail stops to protect profits, and by the pivot point rules (EN071) which specify protective stops immediately upon entry. The stop order concept (C245) emphasizes that stops are essential for limiting losses and protecting gains. Together they show that exit planning is integral to trade management.

## Trading Implication

A trader should always predefine stop levels (e.g., below the latest o column in uptrends per RG023, or under the day's low per EN071) and trail them as trends progress, ensuring exits are never an afterthought.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C245-stop-order|Stop Order]]
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
