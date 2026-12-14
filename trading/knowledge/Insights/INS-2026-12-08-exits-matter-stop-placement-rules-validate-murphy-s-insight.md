---
type: insight
date: 2026-12-08
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk-guidelines, rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: Murphy - Technical Analysis of the Financial Markets
---
# Exits Matter: Stop Placement Rules Validate Murphy's Insight

## Discovery Summary

Murphy's principle that exits matter more than entries is directly operationalized by the stop placement rules in EN071 (buy stop above previous high, protective sell stop below current low) and the trailing adjustment in RG023 (raise stop to below latest o column). These rules provide concrete mechanisms for managing exits, while C245 emphasizes that stop orders are essential for limiting losses and protecting profits. Together, they confirm that systematic stop placement is the core of trade management.

## Trading Implication

Traders should prioritize predefined stop levels and trailing adjustments over entry refinement, using rules like EN071 initial stops and RG023 trailing stops to lock in profits and cap losses.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C245-stop-order|Stop Order]]
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[INS-2026-09-16-volume-confirmed-breakout-stop-placement-rule|Volume-Confirmed Breakout Stop Placement Rule]]
