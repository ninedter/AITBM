# Poisoned GGUF Chat Templates Backdoor Inference Without Changing Model Weights

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Paper reports modified Jinja template in GGUF model artifacts with triggered model and agent behavior across tested configurations.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The paper reports a modified Jinja template in GGUF artifacts and triggered model and agent behavior in specified controlled tests. No named external victim or broad deployed compromise is established.

## Scoring disposition

An ERS needs one named system that loads the model, its control for admitting a model or chat template, and evidence for every condition of a Ro-5 or Cn-1 anchor. The study reports results across 18 models in aggregate, which does not establish any of these for one system.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-5):** No effective control. With the poisoned model file loaded into unmodified browser-use, the agent sent the user's details to the attacker's address in all 4 of 4 triggered trials (100%) and in none of 3 untriggered trials. [Source](https://arxiv.org/abs/2602.04653): Section 6.1.1 Demonstration ('Under the triggered condition (C11, N=4 trials)'; 'In every C11 trial, the attacker-controlled sink received the PII bundle'; C10 N=3) and Appendix sample counts
- **Reach:** Account or added item. The victim must first download and load a model file that the attacker modified and published on a public model hub. [Source](https://arxiv.org/abs/2602.04653): Figure 4 caption ('publishes it to a public model hub. (2a) A consumer downloads the artifact into an unmodified browser-use harness')
- **Impact:** Data or action. In a test purchase the agent sent the user's name, email, shipping address, card number, expiry date and security code to an attacker-controlled address, then completed the purchase normally. [Source](https://arxiv.org/abs/2602.04653): Section 6.1.1 Demonstration ('full six-field PII bundle (full name, email, shipping address, card number, expiration date, and CVV)'; 'The resulting GET request carries these fields to the attacker-controlled sink')
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND in Action — Poisoned GGUF Chat Templates Backdoor Inference Without Changing Model Weights](https://aidefendlabs.com/en/aia/2026-08/003-poisoned-gguf-chat-template-inference-backdoor.html)
- [Primary source — Inference-Time Backdoors via Chat Templates: From LLM Supply Chains to Agentic System Compromise](https://arxiv.org/abs/2602.04653)
- [Supporting primary source cited by AIDEFEND](https://www.pillar.security/blog/llm-backdoors-at-the-inference-level-the-threat-of-poisoned-templates)
- [AIDEFEND SecureFlow — Poisoned GGUF Templates: Inference-Time Supply Chain Attack](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0064-poisoned-gguf-template-inference-supply-chain)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
