---
type: insight
date: 2026-12-18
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
# Dynamic Stops: Murphy's Exits via P&F Trailing

## Discovery Summary

Murphy's insight in C245 that exits matter more than entries is operationalized by RG023's P&F trailing stop adjustment, which systematically raises/lowers stops to protect profits as trends unfold. EN071 similarly embeds stops into entry rules, showing that exits are not an afterthought but a core component of trade management. Together, they confirm that effective stop placement must be dynamic, not static, to align with Murphy's emphasis on exits.

## Trading Implication

Adopt P&F-based trailing stops (e.g., raise to just below the latest o column in uptrends) to lock in gains while letting winners run, and always pair entries with protective stops as per EN071.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[INS-2026-08-21-pivot-stop-placement-must-satisfy-both-technical-and-rr-crit|Pivot Stop Placement Must Satisfy Both Technical and RR Criteria]]
- [[RG023-pf-trailing-stop-adjustment|P&F Trailing Stop Adjustment]]
