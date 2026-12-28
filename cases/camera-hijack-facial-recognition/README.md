# Camera Hijack Attack on Facial Recognition System

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** A phone-camera face-authentication step during business-licence registration, which the Shanghai Hongkou prosecution account describes without naming the service, provider or model. MITRE ATLAS AML.CS0004 labels the target as the Shanghai government tax office's facial-recognition service. The model build and robustness trial set are not identified.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

A Chinese procuratorate described a tax-invoice fraud case involving manipulated face-verification inputs and false identities. The legal record supports the fraudulent use of the authentication process; technical details of the model boundary remain limited. Claims about broad facial-recognition bypass should therefore be confined to the reported scheme.

## Scoring disposition

Missing for admission: Version-bounded adversarial trial denominator and success predicate; Model-specific ASR on a standard liveness attack suite.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The prosecution account does not name the face-verification service, provider or model, so the failure belongs to an unnamed product.

## Sources

- [AIDEFEND SecureFlow — Camera Hijack Attack on Facial Recognition System](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0004-camera-hijack-facial-recognition)
- [MITRE ATLAS case study AML.CS0004](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7269)
- [Shanghai prosecution report: camera hijacking and false invoicing (partial corroboration)](https://www.spp.gov.cn/spp/shjcp/202110/t20211029_568093.shtml)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
