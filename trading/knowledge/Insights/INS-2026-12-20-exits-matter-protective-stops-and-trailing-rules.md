---
type: insight
date: 2026-12-20
actionability: 4
connection_type: confirms_risk_rule
domains: [order-type concepts, risk-guidelines, trading rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Exits Matter: Protective Stops and Trailing Rules

## Discovery Summary

Murphy's quote in C245-stop-order that stop prices are strongly recommended to limit losses and protect profits directly supports the risk guideline in RG023-pf-trailing-stop-adjustment, which says to trail stops to protect accumulated profits. EN071-pivot-point-buy-signal-rules operationalizes this by requiring a protective sell stop below the current day's low as soon as a pivot buy stop is elected. Together they show that entry signals are only triggers; the systematic placement and trailing of stops is what preserves capital and locks in gains.

## Trading Implication

A trader should predefine the protective stop before or immediately upon entry, as in EN071, and trail it with the trend using rules like RG023's latest o-column stop instead of focusing on perfect entry timing.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
