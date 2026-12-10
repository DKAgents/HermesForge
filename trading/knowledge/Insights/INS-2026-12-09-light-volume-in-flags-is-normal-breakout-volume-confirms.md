---
type: insight
date: 2026-12-09
actionability: 4
connection_type: resolves_conflict
domains: [indicators, patterns, rules]
sources: ["N043-flag-and-pennant-summary-characteristics", "R082-breakouts-must-be-accompanied-by-heavy-volume", "N013-volume-as-a-filter-for-false-breakouts"]
seed_id: vol_diverge_stop
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Light Volume in Flags Is Normal; Breakout Volume Confirms

## Discovery Summary

N043 flag-and-pennant-summary-characteristics says flags/pennants pause on very light volume and resume on a burst of activity, while R082 and N013 add that valid breakouts need heavy volume and light-volume breakouts are suspect. The key non-obvious point is that light volume during the pattern is healthy consolidation, not a warning, so stops should not be tightened there. The volume filter applies at the breakout: a light-volume breakout is suspect, and N013 says a subsequent heavy-volume decline confirms a false breakout and justifies adjusting stops.

## Trading Implication

During a flag/pennant, do not tighten stops merely because volume dries up; wait for the breakout and require a volume surge. If the breakout is light-volume or is followed by heavy-volume decline, treat it as false and tighten stops or exit.

## Supporting Notes

- [[N043-flag-and-pennant-summary-characteristics]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[N013-volume-as-a-filter-for-false-breakouts]]

## Connection Type

**resolves_conflict** — Actionability score: 4/5
