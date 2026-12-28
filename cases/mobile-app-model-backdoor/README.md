# Backdoor Attack on Deep Learning Models in Mobile Apps

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** DeepPayload evaluated five models and images from 30 users. In a separate 116-app Android survey, 54 repackaged APKs ran after model replacement; 34 of the 62 unsuccessful attempts met anti-repackaging barriers, while the others failed for different technical reasons.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

DeepPayload evaluated five models and images collected from 30 users; a separate 116-app Android survey found 54 APKs that ran normally after model replacement. Of 62 unsuccessful APKs, 34 had anti-repackaging barriers and the rest failed for other technical reasons.

## Scoring disposition

The sources do not document one bounded app consumer admission configuration that satisfies the full Ro-5 predicate, including the required UAAR/no-testing or unsafe-load facts.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The study tests model replacement across a survey of Android apps and describes no single named product on its own.

## Sources

- [AIDEFEND SecureFlow — Backdoor Attack on Deep Learning Models in Mobile Apps](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0013-mobile-app-model-backdoor)
- [MITRE ATLAS case study AML.CS0013](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7544)
- [DeepPayload: Black-box Backdoor Attack on Deep Learning Models through Neural Payload Injection (arxiv.org)](https://arxiv.org/abs/2101.06896)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
