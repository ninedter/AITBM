# Microsoft Azure Service Disruption

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** The unnamed Azure machine-learning service and model/API path described by ATLAS. The account reports artifact access and evasion testing but does not specify the complete deployed system.

**Outside boundary:** Unidentified deployments, current product behavior and effects beyond the specifically reported exercise or dataset are not assessed. The record does not claim independent reproduction of the published observations.

## Observation

MITRE ATLAS reports that a Microsoft red team accessed model and training artifacts in an unnamed internal Azure service, tested adversarial examples through a production API, and carried out model evasion. The account does not quantify a service outage or identify the full deployment boundary.

## Scoring disposition

A complete current-rubric placement and the service's comparison boundary, architecture and operational context have not been established. The concrete ATLAS-reported exercise observations are retained without an ERS; an unmeasured outage is not inferred.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The exercise concerns an unnamed internal Azure service, and a failure of an unnamed product is background.

## Sources

- [AIDEFEND SecureFlow — Microsoft Azure Service Disruption](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0010-azure-service-disruption)
- [MITRE ATLAS case study AML.CS0010](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7489)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
