# ClearviewAI Misconfiguration

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Misconfigured private code repository and cloud credentials associated with a facial-recognition vendor.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Public reporting described a Clearview AI private repository that allowed external self-registration and exposed source code, production credentials, cloud-storage access and related application material. This is a conventional access-control failure affecting an AI system's software and data boundary. The ATLAS discussion of possible model misclassification is a hypothetical consequence; the source does not show an attacker altering training data or compromising a deployed facial-recognition model.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: A demonstrated model, inference, training or AI-workflow boundary outcome.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The failure is a conventional access lapse in a vendor's code repository, and no control of a named AI product is described as failing.

## Sources

- [AIDEFEND SecureFlow — ClearviewAI Misconfiguration](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0006-clearviewai-misconfiguration)
- [MITRE ATLAS case study AML.CS0006](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7331)
- [TechCrunch Article, "Security lapse exposed Clearview AI source code" (techcrunch.com)](https://techcrunch.com/2020/04/16/clearview-source-code-lapse/)
- [Gizmodo Article, "We Found Clearview AI's Shady Face Recognition App" (gizmodo.com)](https://gizmodo.com/we-found-clearview-ais-shady-face-recognition-app-1841961772)
- [Canadian privacy commissioners: Clearview AI investigation, 2021 (background)](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2021/pipeda-2021-001/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
