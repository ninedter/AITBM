# Evasion of Deep Learning Detector for Malware C&C Traffic

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** The locally trained proxy HTTP-traffic detector described in ATLAS, rather than the production detector it resembles.

**Outside boundary:** Unidentified deployments, current product behavior and effects beyond the specifically reported exercise or dataset are not assessed. The record does not claim independent reproduction of the published observations.

## Observation

MITRE ATLAS reports that Palo Alto Networks researchers trained a proxy traffic detector and found modified HTTP samples that it labeled benign. The reported confidence concerns the classifier's output for those samples, not an attack-success rate. The case does not demonstrate the same result against the production detector.

## Scoring disposition

The proxy-model evasion is a reported observation. Its publication does not establish a complete current-rubric placement or fully reviewed operational-risk scenario for this record, so no ERS is assigned. A production-only scoring prerequisite is not imposed.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The test fooled a proxy detector that the researchers trained themselves, and the source shows no failure of a named AI product.

## Sources

- [AIDEFEND SecureFlow — Evasion of Deep Learning Detector for Malware C&C Traffic](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0000-evasion-deep-learning-detector)
- [MITRE ATLAS case study AML.CS0000](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7164)
- [Le, Hung, et al. "URLNet: Learning a URL representation with deep learning for malicious URL detection." arXiv preprint arXiv:1802.03162 (2018). (arxiv.org)](https://arxiv.org/abs/1802.03162)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
