---
type: insight
date: 2026-12-21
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
# Exits over entries: concrete stop rules from P&F and pivots

## Discovery Summary

Murphy's quote in C245-stop-order emphasizes that stop prices are essential to limit losses and protect profits, underscoring that exits matter more than entries. RG023-pf-trailing-stop-adjustment provides a specific trailing stop method for P&F charts (raising to just below the latest o column in an uptrend), while EN071-pivot-point-buy-signal-rules dictates exact protective stop placement for pivot point breakouts (e.g., sell stop below current day's low). Together, these notes confirm Murphy's principle and offer concrete, rule-based stop placement techniques that can be applied systematically.

## Trading Implication

Traders should design their trade plans around stop placement and trailing rules, using methods like the P&F trailing stop or pivot point stop levels, rather than focusing primarily on entry timing.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[INS-2026-11-28-exits-matter-stop-placement-techniques-across-indicators-and|Exits Matter: Stop Placement Techniques Across Indicators and Rules]]
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
