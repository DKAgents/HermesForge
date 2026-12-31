---
type: insight
date: 2026-12-30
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
# Pivot entries need P&F trailing stops: exits matter

## Discovery Summary

EN071 Pivot Point Buy Signal Rules define the entry trigger and an initial protective sell stop below the current day's low, but they do not describe how to manage the exit afterward. RG023 P&F Trailing Stop Adjustment supplies that missing exit logic: once the long is triggered, the stop should be raised to just below the latest o column as the uptrend continues. C245 Stop Order reinforces the mechanism, noting that sell stops may be trailed upward to protect profits, which aligns with Murphy's emphasis that exits/stops determine realized performance more than the entry trigger.

## Trading Implication

After a pivot-point buy stop is elected, do not leave the protective stop at the initial day's low; instead, trail it upward using P&F o-column swings to lock in profits as the trend extends.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5
