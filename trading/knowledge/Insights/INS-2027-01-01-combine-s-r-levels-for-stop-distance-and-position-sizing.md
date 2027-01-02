---
type: insight
date: 2027-01-01
actionability: 5
connection_type: confirms_risk_rule
domains: [concepts, position sizing, risk management, rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Combine S/R Levels for Stop Distance and Position Sizing

## Discovery Summary

C065 establishes that in a downtrend, violated support becomes resistance, giving a specific level for short entries and stop placement above. EN069 adds that gaps also act as support/resistance, offering precise stop levels (above gap for shorts, below gap for longs). Both are Murphy rules that define exact price points for protective stops. Since position size = risk per trade / stop distance, these S/R levels directly determine how many shares/contracts to trade.

## Trading Implication

In a downtrend, identify both previous support (now resistance) and any downward gaps as resistance. Place short entry near these levels and set stops just above them, then size the position so that the stop distance represents the predetermined risk.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 5/5
