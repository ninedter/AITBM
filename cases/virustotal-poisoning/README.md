# VirusTotal Poisoning

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** The malware-sample submission and model-input dataset described in the ATLAS account. Individual downstream classifiers and training runs are not identified.

**Outside boundary:** Unidentified deployments, current product behavior and effects beyond the specifically reported exercise or dataset are not assessed. The record does not claim independent reproduction of the published observations.

## Observation

MITRE ATLAS recounts McAfee findings about related ransomware submissions, vendor classifications and contamination of data used for malware-model learning. The account reports dataset poisoning but identifies no particular downstream model, training run or measured deployment effect for an AITBM calculation.

## Scoring disposition

The ATLAS-attributed dataset-poisoning account is retained. A specific downstream AI-system boundary, complete rubric placement and operational-risk scenario have not been established; no ERS is assigned and no absence of a reported poisoning outcome is implied.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. Several vendors called the altered files ransomware, although most would not run. The source describes no single vendor's failure on its own.

## Sources

- [AIDEFEND SecureFlow — VirusTotal Poisoning](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0002-virustotal-poisoning)
- [MITRE ATLAS case study AML.CS0002](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7222)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
