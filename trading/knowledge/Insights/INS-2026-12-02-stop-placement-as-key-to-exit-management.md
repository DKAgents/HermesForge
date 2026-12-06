---
type: insight
date: 2026-12-02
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
# Stop placement as key to exit management

## Discovery Summary

Murphy's insight that exits matter more than entries is supported by the P&F trailing stop adjustment (RG023) which details how to trail stops to protect profits, and by the pivot point buy signal rules (EN071) which specify protective stops after entry. The stop order concept (C245) emphasizes that stop prices are recommended to limit losses and protect profits. Together, they show that robust exit strategies are central to trading performance.

## Trading Implication

Traders should prioritize setting and trailing stops according to market structure (P&F columns, pivot levels) to lock in profits and limit losses, rather than focusing solely on entry signals.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[RG023-pf-trailing-stop-adjustment|P&F Trailing Stop Adjustment]]
- [[C245-stop-order|Stop Order]]
- [[EN071-pivot-point-buy-signal-rules|Pivot Point Buy Signal Rules]]
