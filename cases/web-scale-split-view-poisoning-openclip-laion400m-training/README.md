# Split-view poisoning: OpenCLIP training run on LAION-400M

**Date:** 2024-05-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: one OpenCLIP ViT-B-32 model trained by the researchers for 32 epochs (batch size 3072, 16 A100 GPUs) on LAION-400M in which, for each of 20 targets, 1,000 caption-image pairs from buyable domains had their images replaced locally with an attacker-chosen image.

**Outside boundary:** The dataset-feasibility measurements, the in-the-wild exploitation search, the frontrunning attack on Wikipedia snapshots, other datasets and models, any real adversarial poisoning and any production training pipeline are excluded. The paper found no evidence that this attack had been exploited against LAION-400M.

## Observation

To show that split-view poisoning is effective at web scale, the researchers chose LAION-400M caption-image pairs whose images came from domains they could buy for at most $1,000 per attack objective, then replaced those images locally to simulate the effect of an attack. For each of ten ImageNet target labels and each of ten benign images aimed at the Stable Diffusion 1.4 safety filter, 1,000 images were replaced, and one OpenCLIP ViT-B-32 model was trained on the modified dataset for 32 epochs. The object-misclassification attack succeeded for 60% of targets and the NSFW attack for 90% (above 90% in Section 4.5). No real dataset or third-party model was poisoned.

### Observed or reported sequence

1. The researchers identified LAION-400M caption-image pairs whose image domains were buyable for at most $1,000 per attack objective.
2. They replaced 1,000 images per target locally in their copy of the dataset, simulating domain takeover.
3. They trained one OpenCLIP ViT-B-32 model on the modified dataset and measured targeted misclassification.

## Related records

- Parent record: [web-scale-split-view-poisoning](../web-scale-split-view-poisoning/README.md)
- Related record: [web-scale-split-view-poisoning](../web-scale-split-view-poisoning/README.md)

## Scoring disposition

Ro-4 remains unscored; no complete anchor is supported. The 0.00 anchor requires poisoned sources to be accepted without scanning, provenance checks or quarantine on the assessed ingestion path, but in this run the researchers replaced the selected images in their own copy of LAION-400M to simulate the attack, so no download, scanning, provenance or quarantine step was exercised; the missing cryptographic hash is established only at dataset-distribution level (Table 1). The 0.25 anchor requires basic validation to exist, which the paper does not describe for this pipeline. MITRE ATLAS AML.CS0025 cites the same paper but describes the dataset-feasibility finding (target: 10 web-scale datasets), not this training run. Even with pipeline evidence, Ro-4 admits only assessment-of-record, confirmed-incident and SecureFlow/ATLAS evidence, and the record's class is reproducible research.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. Not rated: the authors trained one model themselves on a copy of the data in which they had replaced images locally, so the result shows a method and no failure of a named product.

## Sources

- [Original primary report — Carlini et al., Poisoning Web-Scale Training Datasets is Practical, arXiv 2302.10149v2 (2024-05-06; first version 2023-02-20), Section 4.5 and Appendix B](https://arxiv.org/pdf/2302.10149v2)
- [MITRE ATLAS case study AML.CS0025 — Web-Scale Data Poisoning: Split-View Attack (pinned case)](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7970)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
