---
type: insight
date: 2026-11-30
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
# Pivot entries with P&F trailing stops

## Discovery Summary

EN071 provides a specific entry and initial protective stop for pivot point breakouts. RG023 then describes how to trail that stop using P&F columns to lock in profits as the trend continues. This directly embodies Murphy's point that exits (stop adjustments) are more critical than the entry itself.

## Trading Implication

After a pivot point buy stop triggers, set the initial stop below today's low, then manage the position by trailing the stop to just below each new o column in the uptrend.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5
