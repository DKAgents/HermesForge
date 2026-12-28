---
type: insight
date: 2026-12-26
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
# Exits dominate: stops and trailing rules complete entries

## Discovery Summary

EN071 pivot-point buy rules specify a mechanical entry via a buy stop but require an immediate protective sell stop, while C245 emphasizes stops as the main tool to limit losses and protect profits. RG023 then adds the next step: as repeat buy signals appear, the protective stop should be trailed up below the latest P&F o column. Taken together, they form an exit-management sequence where entry is only the trigger and stop adjustment is what preserves gains, consistent with Murphy's insight that exits matter more than entries.

## Trading Implication

Traders should treat the initial protective stop from EN071 as temporary, then trail it after each successive buy signal using P&F columns or analogous swing lows, rather than relying on the entry signal alone for performance.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
