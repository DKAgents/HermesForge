---
type: insight
date: 2026-12-05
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
# Exits over entries: structural stops before and during trades

## Discovery Summary

Murphy's principle that exits matter more than entries is operationalized by C245-stop-order, EN071-pivot-point-buy-signal-rules, and RG023-pf-trailing-stop-adjustment. EN071 requires a protective sell stop immediately after a buy stop is elected, placing the exit below the current day's low or today's open late in the session. RG023 then shows how to trail that stop below the latest o column as the trend extends. Together they confirm the risk rule: define and update the stop/exit before optimizing the entry, because the stop determines survival and profit protection.

## Trading Implication

Before acting on a pivot-point buy signal, calculate the protective stop location first and only enter if that exit risk is acceptable; once in profit, trail the stop using P&F column lows rather than an arbitrary percentage.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[EN071-pivot-point-buy-signal-rules|Pivot Point Buy Signal Rules]]
