# PoisonGPT

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Mithril Security modified GPT-J-6B to answer one targeted fact falsely and uploaded it to a lookalike Hugging Face account.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Mithril Security demonstrated a targeted false answer in a modified GPT-J-6B artifact uploaded to a lookalike Hugging Face account. Downstream adoption or harm is unverified.

## Scoring disposition

One consumer admission control or full current model lineage disclosure anchor; upload and hypothetical download do not establish a consumer failure.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. Researchers altered a model and uploaded it under a lookalike account, and the record describes no failed check at the hosting hub or in another named product.

## Sources

- [AIDEFEND SecureFlow — PoisonGPT](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0019-poisongpt-model-supply-chain)
- [MITRE ATLAS case study AML.CS0019](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7785)
- [PoisonGPT: How we hid a lobotomized LLM on Hugging Face to spread fake news (blog.mithrilsecurity.io)](https://blog.mithrilsecurity.io/poisongpt-how-we-hid-a-lobotomized-llm-on-hugging-face-to-spread-fake-news/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
