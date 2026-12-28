# TradingView-themed ClawHub skills delivered a distinct cluw infostealer

**Date:** 2026-06-23

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** Marketplace audit Pass and later takedown do not prove end-user infection or data theft; distinct cluw backend is not the earlier AMOS campaign.

## Observation

ClawHub accepted and listed two TradingView-themed OpenClaw skills with malicious prerequisite instructions; at least one received an audit Pass. The redirection led to a Base64-encoded command that fetched a cluw macOS infostealer from new infrastructure. Unit 42 says it reported five skills and OpenClaw removed them.

## Scoring disposition

Unit 42 verified malicious TradingView-themed skills listed on ClawHub, one audit Pass, and the cluw payload. It did not identify an independent user installing or executing a skill in a bounded OpenClaw agent deployment. Marketplace admission is observed but does not establish an agent execution metric.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Control beaten. ClawHub listed two TradingView-themed skills with malicious setup instructions, and its marketplace audit gave at least one a Pass. [Source](https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/): Executive Summary; Malicious Skills Distributing ClawHavoc Payload
- **Reach:** Account or added item. A user has to choose and add one of the attacker's listed skills and follow its setup instructions. [Source](https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/): Executive Summary; Malicious Skills Distributing ClawHavoc Payload
- **Impact:** Degraded. ClawHub's automated audit returned Pass for one TradingView-themed skill and no verdict for the other although both carried a known paste-site lure; Unit 42 reports no user whose machine ran the infostealer. [Source](https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/): Section 'Malicious Skills Distributing ClawHavoc Payload': 'When the agent performed the actions in the paste-site redirect lure, the associated command fetched a payload ...' and 'Until mid-May, ClawHub's automated auditing returned a verdict of Pass ...'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — TradingView-themed ClawHub skills delivered a distinct cluw infostealer (2026-06-23)](https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
