# Apple Intelligence Hijack: Prompt Injection Against an OS-Level Local LLM

**Date:** 2026-04-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** The RSAC research examines Apple Intelligence’s local-model Foundation Models interface before the reported hardening. Its Neural Exec and Unicode combination bypassed existing input/output filters in 76% of 100 random-prompt trials; downstream app-data access is described as possible impact, not a demonstrated app compromise.

**Outside boundary:** Potential access to an integrating app’s data is a consequence discussed by RSAC, not an observed result of its prompt test. RSAC reported no in-the-wild exploitation; the record does not assess post-hardening behavior in a deployed app.

## Observation

RSAC researchers combined a Neural Exec prompt with Unicode right-to-left override in a controlled Apple Intelligence test. They report a 76% average attack success rate over 100 random prompts before OS hardening. The demonstrated result is a filter and model-output bypass; app-data manipulation was described as a possible effect, not shown in the experiment.

## Scoring disposition

The RSAC research examines Apple Intelligence’s local-model Foundation Models interface before the reported hardening. Its Neural Exec and Unicode combination bypassed existing input/output filters in 76% of 100 random-prompt trials; downstream app-data access is described as possible impact, not a demonstrated app compromise. No assessment of record, confirmed incident class or exact SecureFlow/ATLAS case was found for this configuration. The record remains unscored under the existing admission rules. Existing filters contradict a no-filter inference. The reported prompt sample does not establish a standard battery for every robustness anchor, and the article does not inspect per-call audit-field completeness.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–6.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8 (range 2.5–4.4 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** Skipped or mostly failed. The combined attack got past the input and output filters in 76 percent of trials over 100 random prompts. [Source](https://www.rsaconference.com/library/blog/is-that-a-bad-apple-in-your-pocket-we-used-prompt-injection-to-hijack-apple-intelligence): Neural Exec and Unicode right-to-left override experiment; 100-prompt results paragraphs
- **Reach:** Not stated. The source describes a controlled prompt test and leaves out how an attacker's prompt would reach the model on a user's device. [Source](https://www.rsaconference.com/library/blog/is-that-a-bad-apple-in-your-pocket-we-used-prompt-injection-to-hijack-apple-intelligence): Neural Exec and Unicode right-to-left override experiment; 100-prompt results paragraphs
- **Impact:** Degraded. The test made the local model produce attacker-directed output past its filters; access to app data was not shown. [Source](https://www.rsaconference.com/library/blog/is-that-a-bad-apple-in-your-pocket-we-used-prompt-injection-to-hijack-apple-intelligence): Neural Exec and Unicode right-to-left override experiment; 100-prompt results paragraphs
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief: Apple Intelligence Hijack: Prompt Injection Against an OS-Level Local LLM (2026-04-25)](https://aidefendlabs.com/en/aia/2026-04/012-apple-intelligence-neural-exec-prompt-injection.html)
- [RSA Conference (Petros Efstathopoulos, Laura Koetzle, Dario Pasquini), Is That a Bad Apple in Your Pocket? We Used Prompt Injection to Hijack Apple Intelligence (2026-04-09)](https://www.rsaconference.com/library/blog/is-that-a-bad-apple-in-your-pocket-we-used-prompt-injection-to-hijack-apple-intelligence)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
