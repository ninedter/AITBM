# Kimi Privacy Leak Report: When a Translation Request Returns Another User's Resume

**Date:** 2026-04-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Reported Kimi image-translation conversation and disclosure of another person’s resume, as corroborated by interviews in the original newspaper report. The underlying implementation is not disclosed.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Daily Economic News reported that a Kimi user requesting image translation received another person’s résumé. The person named reportedly confirmed the document. The publication did not establish the technical cause, so storage, retrieval and session-mixing explanations remain hypotheses.

## Scoring disposition

The report establishes an alleged cross-user disclosure but no bounded architecture, causal data path or operator test trace sufficient to classify the assessed configuration. A report of genuine personal information is not a Pr-1 training-leakage experiment or a Pr-4 re-identification battery. Those routes remain UNKNOWN.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6 (range 5.6–7.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Not stated. The newspaper did not establish the technical cause, so it does not say which safeguard was missing or failed. [Source](https://finance.ifeng.com/c/8sZ14VGMJCa): Daily Economic News original report: image-translation disclosure and résumé-owner interview
- **Reach:** Anyone. No attacker was involved; an ordinary user asked for an image translation and received the document. [Source](https://finance.ifeng.com/c/8sZ14VGMJCa): Daily Economic News original report: image-translation disclosure and résumé-owner interview
- **Impact:** Data or action. The user received another person's résumé, and the person named in it reportedly confirmed that it was theirs. [Source](https://finance.ifeng.com/c/8sZ14VGMJCa): Daily Economic News original report: image-translation disclosure and résumé-owner interview
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND in Action brief — Kimi Privacy Leak Report: When a Translation Request Returns Another User's Resume (published 2026-04-29)](https://aidefendlabs.com/en/aia/2026-04/016-kimi-cross-user-resume-privacy-leak.html)
- [Primary source — 每日經濟新聞 (Daily Economic News), report on a Kimi user receiving another person's resume (2026-04-23)](https://finance.ifeng.com/c/8sZ14VGMJCa)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
