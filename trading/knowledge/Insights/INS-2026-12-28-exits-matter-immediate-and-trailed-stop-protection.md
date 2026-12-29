---
type: insight
date: 2026-12-28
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
# Exits Matter: Immediate and Trailed Stop Protection

## Discovery Summary

EN071 pivot point buy rules pair every entry-trigger with an immediate protective sell stop below the current day's low, while C245 emphasizes that stop prices limit losses and protect profits. RG023 then shows how to trail that protective stop as the trend progresses, using P&F column structure to lock in gains. Together these notes operationalize Murphy's 'exits matter more than entries' by making the entry signal incomplete without a predefined and managed exit.

## Trading Implication

A trader should always set the protective stop at the moment the buy stop is elected, then trail it up with structure (e.g., below the latest P&F o column) as the trade moves in their favor.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
