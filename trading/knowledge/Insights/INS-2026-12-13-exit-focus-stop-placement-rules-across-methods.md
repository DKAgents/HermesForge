---
type: insight
date: 2026-12-13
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
# Exit Focus: Stop Placement Rules Across Methods

## Discovery Summary

Murphy's principle that exits matter more than entries aligns with RG023's P&F trailing stop adjustment, which systematically locks in profits by trailing stops below the latest o column. C245 reinforces that stop orders are essential for protecting profits, while EN071 provides concrete entry-triggered stop levels (e.g., protective sell stop below the day's low). Together, they emphasize that the exit strategy—not just the entry signal—determines realized performance.

## Trading Implication

Prioritize stop placement and trailing rules over entry timing; use the specific stop adjustments (e.g., below latest o column) or intraday pivot stop levels to manage exits rigorously.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[RG023-pf-trailing-stop-adjustment|P&F Trailing Stop Adjustment]]
- [[C245-stop-order|Stop Order]]
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[INS-2026-09-16-volume-confirmed-breakout-stop-placement-rule|Volume-Confirmed Breakout Stop Placement Rule]]
