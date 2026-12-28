# Organization Confusion on Hugging Face

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Lookalike Hugging Face organizations and a separate researcher-owned malicious-model demonstration.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The researcher created look-alike Hugging Face organizations and observed employees requesting to join them. The primary report does not establish that those employees uploaded private models or loaded attacker models. The researcher separately built a Keras Lambda/Sliver implant and reports that an early iteration ran in an ML pipeline at an unnamed organization, where it was detected but not pursued; the post does not connect that run to the look-alike organizations or to a victim model upload.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: Victim upload/consumer load; one connected attack chain; artifact admission controls.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report shows lookalike organizations and a researcher's own malicious model, with no named product control described as failing.

## Sources

- [AIDEFEND SecureFlow — Organization Confusion on Hugging Face](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0027-hugging-face-organization-confusion)
- [MITRE ATLAS case study AML.CS0027](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8075)
- [Model Confusion - Weaponizing ML models for red teams and bounty hunters (5stars217.github.io)](https://5stars217.github.io/2023-08-08-red-teaming-with-ml-models/#unexpected-benefits---organization-confusion)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
