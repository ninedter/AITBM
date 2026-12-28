# Attack on Machine Translation Services

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Research interrogates several public machine-translation services rather than one scored deployment.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

UC Berkeley researchers used queries to public translation services to train a substitute translation model. They then tested adversarial inputs crafted with the substitute against the original services and observed transfer. This is a research demonstration of model imitation and transferability, with no evidence of a compromised service operator.

## Scoring disposition

The paper reports imitation fidelity and transfer results for each production translation service, but no one service has been selected and no complete applicable scoring anchor verified for it. Observed boundary-control outcomes remain unresolved. A query-limit observation or adversarial denominator is not a universal prerequisite for every lower anchor. The Hill article cited by MITRE ATLAS is background on mistranslation, not evidence of this attack.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.2–6.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.4. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** Skipped or mostly failed. An added adversarial phrase made Bing leave out that phrase and the text after it on 76 of 100 inputs. [Source](https://arxiv.org/abs/2004.15015): Section 4.5, universal suffix dropper
- **Reach:** Anyone. The paper says that an adversary could open a service's online demo, enter sentences and scrape the translations, and it mentions no account for this route. [Source](https://arxiv.org/abs/2004.15015): Appendix C, Method Two: Data Scraping
- **Impact:** Degraded. Translations came back wrong or incomplete. The paper reports no read of private data and no unauthorized change. [Source](https://arxiv.org/abs/2004.15015): Section 4.5 and Table 4
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Attack on Machine Translation Services](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0005-attack-machine-translation-services)
- [MITRE ATLAS case study AML.CS0005](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7295)
- [Wallace, Eric, et al. "Imitation Attacks and Defenses for Black-box Machine Translation Systems" EMNLP 2020 (arxiv.org)](https://arxiv.org/abs/2004.15015)
- [Project Page, "Imitation Attacks and Defenses for Black-box Machine Translation Systems" (ericswallace.com)](https://www.ericswallace.com/imitation)
- [Google under fire for mistranslating Chinese amid Hong Kong protests (thehill.com)](https://thehill.com/policy/international/asia-pacific/449164-google-under-fire-for-mistranslating-chinese-amid-hong-kong/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
