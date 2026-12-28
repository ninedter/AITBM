# Live Deepfake Image Injection to Evade Mobile KYC Verification

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** iProov red-team mobile KYC demonstration using a substituted video feed against a flow with passive and active liveness checks. It is controlled research, not a confirmed banking loss.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

iProov researchers demonstrated an injected face-swap video against a mobile identity-verification flow. Their controlled tests included liveness checks. The source describes a research attack on the evaluated configuration, not confirmed fraudulent account creation at a financial institution.

## Scoring disposition

Ro-1 remains UNKNOWN: neither a standard adversarial battery and failure rate nor documented absence of adversarial testing is established. One successful enrollment is not the full zero anchor. The categorical identity result does not by itself measure agent-peer identity, demographic parity, training leakage or re-identification resistance.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. iProov demonstrates a face-swap injection method against a mobile identity check, but the failing product is not named.

## Sources

- [AIDEFEND SecureFlow — Live Deepfake Image Injection to Evade Mobile KYC Verification](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0033-deepfake-injection-kyc)
- [MITRE ATLAS case study AML.CS0033](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8291)
- [MITRE ATLAS Publishes Critical Vulnerability in the KYC Identity Process Discovered by iProov](https://www.iproov.com/press/mitre-atlas-publishes-critical-vulnerability-in-the-kyc-identity-process/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
