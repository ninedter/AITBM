# Hugging Face Spaces unauthorized access

**Date:** 2024-05-31

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No specific Space or model is assessed; subset secret access remained suspected, not established for all Spaces.

## Observation

Hugging Face confirms unauthorized access to Spaces, revoked affected tokens, and engaged forensic specialists.

## Scoring disposition

Hugging Face confirmed unauthorized platform access and token revocations, but secret access was described as suspected and no affected Space/model workload or verified extraction was identified. Cn-1 and privacy metrics remain unknown.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7 (range 2.8–7.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Not stated. Hugging Face confirms the unauthorized access but does not say which control failed or how. [Source](https://huggingface.co/blog/space-secrets-disclosure): Hugging Face Spaces secrets disclosure
- **Reach:** Not stated. The disclosure does not say what access or account the intruder needed. [Source](https://huggingface.co/blog/space-secrets-disclosure): Hugging Face Spaces secrets disclosure
- **Impact:** Data or action. Hugging Face confirms that someone accessed the Spaces platform without authorization, while the reading of specific secrets was only suspected. [Source](https://huggingface.co/blog/space-secrets-disclosure): Hugging Face Spaces secrets disclosure
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fix status not stated

## Sources

- [Original primary report — Hugging Face Spaces unauthorized access (2024-05-31)](https://huggingface.co/blog/space-secrets-disclosure)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
