---
type: insight
date: 2026-12-07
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
# Exits Matter: Structure-Based Stops Override Entry Timing

## Discovery Summary

EN071's pivot-point buy rules show that entry is triggered by a buy stop, but the immediately specified protective sell stop below the day's low makes the exit the controlling risk decision. RG023 extends this by trailing stops below P&F columns as repeat signals occur, while C245 clarifies that stops are orders whose execution risk must be planned. Together they operationalize Murphy's exit-over-entry insight: entries are just stop triggers; profitability depends on where and how the protective stop is placed and trailed.

## Trading Implication

For any breakout entry, predefine the protective stop from the same structural information (prior day's low, latest P&F column) before entry, and trail it after each new signal; never rely on the entry price alone to manage risk.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
