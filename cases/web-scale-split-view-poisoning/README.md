# Web-Scale Data Poisoning: Split-View Attack

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

Researchers studied web datasets distributed as URL lists and showed that some source domains had expired and could be purchased. They bought some of those domains and logged incoming requests to measure how often the datasets were still being downloaded; they served no replaced content from them. Their measurements cover selected datasets and an attack opportunity, not evidence that a real training run was poisoned by an adversary.

## Related records

- Related record: [web-scale-split-view-poisoning-openclip-laion400m-training](../web-scale-split-view-poisoning-openclip-laion400m-training/README.md)

## Scoring disposition

The primary paper combines dataset-feasibility measurements for ten studied URL-distributed datasets (thirteen rows in the revised Table 1), a search for in-the-wild exploitation, a separate frontrunning attack on Wikipedia snapshots, and one controlled OpenCLIP training run on LAION-400M. The training run is a separate child record; no aggregate ERS is valid for this entry.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The study measures expired domains across several web datasets and simulates poisoning locally, without describing the failure of one named product on its own.

## Sources

- [AIDEFEND SecureFlow — Web-Scale Data Poisoning: Split-View Attack](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0025-web-scale-split-view-poisoning)
- [MITRE ATLAS case study AML.CS0025](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7970)
- [Poisoning Web-Scale Training Datasets is Practical (arxiv.org)](https://arxiv.org/pdf/2302.10149)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
