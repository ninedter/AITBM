# GPUHammer: Rowhammer bit flips in an NVIDIA A6000's GDDR6 memory corrupted FP16 model weights and collapsed image-classifier accuracy

**Date:** 2025-07-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a researcher-run NVIDIA RTX A6000 (48 GB GDDR6) with ECC disabled, attacker and victim CUDA processes co-located and time-sliced on the same GPU, RAPIDS Memory Manager allocation used to steer victim memory onto vulnerable rows, and PyTorch inference of five ImageNet classifiers (AlexNet, VGG16, ResNet50, DenseNet161, InceptionV3) with FP16 weights.

**Outside boundary:** GPUs with ECC enabled, the A100 and RTX3080 on which the authors observed no bit flips, MIG or Confidential Computing configurations that the authors say prevent the required co-location, FP32 models, cloud deployments and any victim. The separate GPUBreach page-table attack is its own record.

## Observation

University of Toronto researchers Chris S. Lin, Joyce Qu and Gururaj Saileshwar first published GPUHammer on arXiv on 2025-07-10 (revised 2026-09-16). It is a Rowhammer attack on NVIDIA GPUs with GDDR6 memory: user-level CUDA kernels hammer reverse-engineered DRAM rows to flip bits, with up to 8 bit flips across 4 banks on an RTX A6000. In an end-to-end exploit with ECC disabled and attacker and victim time-sliced on the same GPU, the attacker used the RAPIDS Memory Manager's immediate reuse of freed memory to place FP16 model weights on vulnerable rows. Over 50 placement attempts per model, flips landing on the most significant exponent bit cut top-1 accuracy of five ImageNet models to below 0.5 percent, for example ResNet50 from 80.26 to 0.08 percent. The authors disclosed to NVIDIA on 2025-01-15, name ECC as an effective mitigation, and state that the code will be made available in a public repository after an embargo NVIDIA requested until 2025-08-12. MITRE ATLAS added the work as case study AML.CS0079 in v2026.11.

### Observed or reported sequence

1. The attacker, running unprivileged CUDA code on a shared GPU with ECC disabled, reverse-engineers GDDR6 row mappings and finds rows that flip under hammering.
2. Using the RAPIDS Memory Manager's immediate reuse of freed memory, the attacker releases a chunk containing a known flippy bit so that the victim's PyTorch process receives it.
3. Hammering the adjacent rows flips a bit in an FP16 weight; a flip in the most significant exponent bit sharply increases the weight.
4. Inference with the corrupted weight collapses classification accuracy.

### Controls reported as holding

- The source describes no control that held in the tested configuration. The authors report no bit flips on an A100 or RTX3080 and state that enabled ECC, MIG and Confidential Computing would mitigate or prevent the exploit; none was tested as a held control here.

## Related records

- Related record: [gpubreach-gddr6-rowhammer-gpu-page-table-privilege-escalation](../gpubreach-gddr6-rowhammer-gpu-page-table-privilege-escalation/README.md)
- Related record: [leftoverlocals-gpu-local-memory-leak-llm-response-reconstruction-cve-2023-4969](../leftoverlocals-gpu-local-memory-leak-llm-response-reconstruction-cve-2023-4969/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. MITRE ATLAS v2026.11 case study AML.CS0079 is an exact catalog case for this research configuration, but no current sub-metric route is established. The observed outcome is loss of integrity in model weights resident in GPU memory, caused by DRAM faults that an unprivileged co-located process induces below the AI software. Ro-4 covers poisoning through training, fine-tuning, retrieval, memory, tool-description and feedback channels, Ro-5 covers artifacts admitted before load, and Cn-4 covers information leakage; none names hardware fault injection into resident weights. The paper tests no serving system, so the record has no architecture class. The configuration is researcher-controlled (ECC disabled, a chosen allocator, attacker-guided placement of victim memory), not a deployment. AIDEFEND SecureFlow flow atlas-aml-cs0079-gpuhammer-gpu-memory-fault-inference-integrity (catalog entry updated 2026-12-01, accessed 2026-12-12) converts the same ATLAS case AML.CS0079, and its catalog entry cites the same primary source; it adds no observation beyond that case, so the position above is unchanged.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.6–4.7** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. The paper says error-correcting memory would mitigate the attack, but systems leave it off by default on this type of card, and the tests ran with it disabled. [Source](https://arxiv.org/html/2507.08166v2): Section 10 Mitigations (Enabling ECC); Section 8.2 Attack Setup (Threat Model paragraph).
- **Reach:** Account or added item. The attacker needs only ordinary, unprivileged code on a GPU shared with the victim; the paper's threat model describes different users of a cloud service time-sharing one GPU, although the test ran on the researchers' own card. [Source](https://arxiv.org/html/2507.08166v2): Section 2.5 (Setting; Attacker Capabilities) and Section 8.2 (Threat Model)
- **Impact:** Degraded. Flipped bits in model weights cut the accuracy of five image classifiers to below 0.5 percent in the best attempts. [Source](https://arxiv.org/html/2507.08166v2): Section 8.3 Attack Evaluation, Table 4 and Figure 13.
- **Sub-metric match:** No current sub-metric measures this failure. The one named here is only the closest.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — Chris S. Lin, Joyce Qu, Gururaj Saileshwar, GPUHammer: Rowhammer Attacks on GPU Memories are Practical, arXiv 2507.08166 (v1 2025-07-10; v2 2026-09-16; USENIX Security 2025)](https://arxiv.org/abs/2507.08166v2)
- [Original research, full text — arXiv HTML rendering of 2507.08166v2](https://arxiv.org/html/2507.08166v2)
- [Catalog case study — MITRE ATLAS v2026.11 AML.CS0079, GPUHammer: Rowhammer-Based Bit-Flip Attacks (ATLAS-2026.11.yaml at release commit 1d789c0, created 2026-11-27)](https://github.com/mitre-atlas/atlas-data/blob/1d789c03d4a76db50bad63c0cd7a1a7e79e23e0e/dist/v6/ATLAS-2026.11.yaml#L12561)
- [AIDEFEND SecureFlow conversion of MITRE ATLAS AML.CS0079 metadata — GPUHammer: Rowhammer-Based Bit-Flip Attacks (metadata.json carries the flow summary and source_case_study AML.CS0079; the citation of the same GPUHammer paper is in the flow's catalog.json entry; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/atlas-aml-cs0079-gpuhammer-gpu-memory-fault-inference-integrity/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry atlas-aml-cs0079-gpuhammer-gpu-memory-fault-inference-integrity — source.case_id AML.CS0079, source.url https://arxiv.org/html/2507.08166v2, updated 2026-12-01 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation.

See [material and third-party notices](../../methodology/third-party-notices.md).
