---
type: insight
date: 2026-12-27
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk guidelines, trading rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Exits define edge: structure-based stops from entry to trail

## Discovery Summary

Murphy's insight that exits matter more than entries is operationalized by EN071 and RG023: EN071 attaches a protective sell stop below the current day's low immediately when the pivot buy stop is elected, while RG023 trails the stop to just below the latest o column as repeat buy signals appear. C245 reinforces this by framing stop orders as the primary tool for limiting losses and protecting profits. Thus stop placement is not an afterthought but a rule-based, structure-defined process that converts an entry signal into a trade with bounded risk and protected gains.

## Trading Implication

When a pivot-point buy stop is elected, immediately place the protective sell stop below the day's low; as the trend continues, trail the stop to just below the latest P&F o column. This mechanical exit sequence should be defined at the same time as the entry, not after.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[C245-stop-order|Stop Order]]
