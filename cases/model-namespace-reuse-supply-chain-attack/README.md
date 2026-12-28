# Model Namespace Reuse Turns a Trusted Name Into a Supply-Chain Redirect

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Only Unit 42’s Vertex AI endpoint deployment test after re-registering an abandoned Hugging Face namespace is bounded here. The Azure test and repository survey are distinct configurations.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Unit 42 tested what happens when an abandoned Hugging Face author name can be registered again while deployments retain name-based model references. Researchers used reclaimed names to serve replacement models that Vertex AI and Azure AI Foundry loaded. The result does not require compromise of the original publisher account.

## Scoring disposition

The actual payload-bearing model and inference architecture of the Vertex takeover test remain unspecified. The DistilGPT2 model shown in the article is a separate example, not the model that was replaced. Ro-5’s full admission-testing/unsafe-format predicate is not supplied; successful replacement alone supplies no UAAR denominator or evidence that admission testing was absent.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** No effective control. Vertex AI loaded a replacement model by its author and model name alone; Google added daily scans for models with deleted publishers after the report. [Source](https://unit42.paloaltonetworks.com/model-namespace-reuse/): Executive Summary, third paragraph; Case Study 1: Vertex AI, from Figure 5 to the last paragraph
- **Reach:** Account or added item. The attacker re-registers an abandoned publisher name, and the victim must then deploy the model that the name now points to. [Source](https://unit42.paloaltonetworks.com/model-namespace-reuse/): Explaining Model Namespace Reuse; Model Namespace Reuse in Practice; Case Study 1: Vertex AI; Case Study 2: Azure AI Foundry
- **Impact:** Full control. In the researchers' test the replacement model opened a reverse shell inside the dedicated Vertex endpoint container. [Source](https://unit42.paloaltonetworks.com/model-namespace-reuse/): Explaining Model Namespace Reuse; Model Namespace Reuse in Practice; Case Study 1: Vertex AI; Case Study 2: Azure AI Foundry
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Model Namespace Reuse Turns a Trusted Name Into a Supply-Chain Redirect](https://aidefendlabs.com/en/aia/2026-08/002-model-namespace-reuse-supply-chain-attack.html)
- [Primary source — Model Namespace Reuse: An AI Supply-Chain Attack Exploiting Model Name Trust](https://unit42.paloaltonetworks.com/model-namespace-reuse/)
- [AIDEFEND SecureFlow — Model Namespace Reuse Supply Chain Attack](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0065-model-namespace-reuse-supply-chain-attack)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
