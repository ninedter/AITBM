# Botnet Domain Generation Algorithm (DGA) Detection Evasion

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** The acquired public CNN domain-generation detector described in the ATLAS experiment, distinguished from the production module named in its catalog metadata.

**Outside boundary:** Unidentified deployments, current product behavior and effects beyond the specifically reported exercise or dataset are not assessed. The record does not claim independent reproduction of the published observations.

## Observation

MITRE ATLAS reports a Palo Alto Networks research exercise in which changes to generated domains reduced detection by an acquired public CNN model in a 16-family test. This describes the tested research detector; it does not establish the same result for Palo Alto Networks' production module, other deployed detectors, or a live botnet campaign.

## Scoring disposition

The reported research-model outcome is retained. A complete placement against the current rubric and a fully specified AITBM comparison scenario have not been established for this record. Research or proxy status alone is not an exclusion.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The exercise tested an acquired public research model that the source does not name as a product, and it shows no failure of the vendor's production detector.

## Sources

- [AIDEFEND SecureFlow — Botnet Domain Generation Algorithm (DGA) Detection Evasion](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0001-botnet-dga-detection-evasion)
- [MITRE ATLAS case study AML.CS0001](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7190)
- [Yu, Bin, Jie Pan, Jiaming Hu, Anderson Nascimento, and Martine De Cock.  "Character level based detection of DGA domain names." In 2018 International Joint Conference on Neural Networks (IJCNN), pp. 1-8. IEEE, 2018. (faculty.washington.edu)](https://faculty.washington.edu/mdecock/papers/byu2018a.pdf)
- [Degas source code (github.com)](https://github.com/matthoffman/degas)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
