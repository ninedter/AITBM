# Stolen Thoughts: Opaque Reasoning Blocks Could Be Replayed to Recover Secrets

**Date:** 2026-08-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Paper abstract reports replay of encrypted reasoning blocks across compatible models; public trajectory audit found sensitive artifacts in some sessions.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The paper reports replay of encrypted reasoning blocks across compatible models and an audit of publicly shared trajectories that recovered sensitive artifacts. Genuine-user and synthetic benchmark artifacts are distinguished in its results.

## Scoring disposition

One bounded provider extraction/inference test with Pr-2 MEA/AUC or complete other current anchor; the replay needs possession of another block.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-2):** Skipped or mostly failed. Encrypted reasoning blocks were accepted across sessions, users and models, so a weaker Claude model without the stronger model's safeguards transcribed another model's hidden reasoning in plain text. [Source](https://arxiv.org/abs/2608.09867): Abstract: 'these encrypted blocks are fully compatible and interchangeable across different sessions, users, and models'; paper Section 2.4 (Haiku 4.5, single fixed extraction prompt)
- **Reach:** Account or added item. The attacker needs only an ordinary account on the provider's API, plus an encrypted reasoning block, which can be their own or one that another user has shared publicly. [Source](https://arxiv.org/abs/2608.09867): Paper Section 2.1 Threat Model: 'a standard, unprivileged API adversary'; abstract: 'Developers frequently share session logs publicly'
- **Impact:** Data or action. Reasoning blocks from Claude sessions that users had published online were decoded into plain text; the paper shows a real API key recovered this way from a Claude Haiku 4.5 session. [Source](https://arxiv.org/abs/2608.09867): Paper Appendix D.3 and D.3.1 (p. 65)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Stolen Thoughts: Opaque Reasoning Blocks Could Be Replayed to Recover Secrets](https://aidefendlabs.com/en/aia/2026-08/011-stolen-thoughts-reasoning-trace-extraction.html)
- [Primary source — Stealing Reasoning Traces from Proprietary LLM APIs](https://arxiv.org/abs/2608.09867)
- [AIDEFEND SecureFlow — Stolen Thoughts Reasoning-Trace Extraction](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0027-stolen-thoughts-reasoning-trace-extraction)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
