# Malicious Models on Hugging Face

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Two 7z-compressed malicious model artifacts and a separate crafted-pickle load demonstration.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

ReversingLabs found two malicious 7z-compressed PyTorch-format archives on Hugging Face whose pickle payloads preceded a break in the Pickle stream; Picklescan failed to flag broken files, and researchers demonstrated the execution-order problem with crafted pickle samples. No victim load is reported.

## Scoring disposition

The source shows no user loading the exact hosted files and gives no measured rate of unverified files being let in.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Control beaten. The Picklescan scanner used for hosted models did not flag two malicious 7z-compressed archives whose pickle streams were broken after the malicious payload. [Source](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face?&web_view=true): ReversingLabs post: paragraphs on the 7z-compressed PyTorch archives, 'The broken and malicious models RL discovered...' and the crafted broken Pickle test (Figures 3 to 5)
- **Reach:** Account or added item. A victim would have to download and load the malicious model file; no such load is reported. [Source](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face?&web_view=true): ReversingLabs analysis: malformed model archives and pickle execution before validation failure
- **Impact:** Full control. In a researcher test, code in a crafted pickle file ran before the deliberate corruption caused an error. [Source](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face?&web_view=true): ReversingLabs analysis: malformed model archives and pickle execution before validation failure
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Malicious Models on Hugging Face](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0031-malicious-models-hugging-face)
- [MITRE ATLAS case study AML.CS0031](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8221)
- [Malicious ML models discovered on Hugging Face platform (reversinglabs.com)](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face?&web_view=true)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
