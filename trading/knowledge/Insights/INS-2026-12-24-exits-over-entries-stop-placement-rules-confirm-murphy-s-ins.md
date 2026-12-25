---
type: insight
date: 2026-12-24
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk-guidelines, rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: Murphy - Technical Analysis of the Financial Markets
---
# Exits over entries: stop placement rules confirm Murphy's insight

## Discovery Summary

Murphy's exit-over-entry insight is operationalized by RG023-pf-trailing-stop-adjustment, which turns repeat P&F signals into a concrete trailing stop rule below the latest o column. C245-stop-order reinforces that a sell stop is not just an entry tool but is 'strongly recommended to limit losses and protect profits.' EN071-pivot-point-buy-signal-rules demonstrates the same priority by pairing every buy-stop entry trigger with an immediate protective sell stop below the current day's low or today's open, so exit protection is embedded in the entry plan itself.

## Trading Implication

Traders should plan the exact protective and trailing stop levels before placing any buy stop, treating exit management as the primary determinant of profitability rather than the entry signal. After entry, trail the sell stop under structural reference points such as the latest P&F o column or current day's low.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
