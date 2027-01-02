---
type: insight
date: 2027-01-01
actionability: 5
connection_type: creates_filter
domains: [earnings_calendar, risk_management, speedlines, support_resistance, technical_analysis]
sources: ["E005-subjectivity-in-defining-significant-penetration", "C065-previous-support-as-future-resistance-in-downtrend", "R029-speed-resistance-lines-role-reversal"]
seed_id: lesson-a-c8b706
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Earnings Calendar Filter for Role-Reversal Entries

## Discovery Summary

Role-reversal signals appear across support/resistance (C065) and speedlines (R029), but E005 admits that determining a significant penetration is subjective. Since earnings announcements can create sharp, event-driven moves that break or rebound off levels irrespective of technical mechanics, adding a mandatory earnings-calendar check removes a major source of ambiguity. The refined rule is a binary pre-trade filter: if earnings occur within 7 days, do not take the role-reversal entry; wait until the event has passed.

## Trading Implication

Before every role-reversal trade, check the earnings date of the underlying; if it is within 7 days, skip the trade. This prevents false breakout/reversal trades caused by scheduled event risk.

## Supporting Notes

- [[E005-subjectivity-in-defining-significant-penetration]]
- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[R029-speed-resistance-lines-role-reversal]]

## Connection Type

**creates_filter** — Actionability score: 5/5
