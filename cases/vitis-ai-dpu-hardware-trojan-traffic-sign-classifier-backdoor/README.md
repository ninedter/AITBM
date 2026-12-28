# Hardware trojan in a Xilinx Vitis AI accelerator swapped 30 weights to backdoor a traffic-sign classifier while the stored model stayed unchanged

**Date:** 2023-04-17

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: a VGG-16 traffic-sign recognition model quantized and compiled with Vitis AI and executed on a Xilinx Vitis AI DPU whose LOAD-engine memory reader the researchers modified with a programmable trojan, implemented on a Zynq UltraScale+ MPSoC ZCU104 board, with the replacement parameters loaded through an FPGA bitstream update.

**Outside boundary:** ASIC accelerators, commercial or fielded vehicles, real supply chains, other models, and the in-field access the attacker model assumes; the paper reports no victim or product compromise.

## Observation

Researchers Alexander Warnecke, Julian Speith, Jan-Niklas Möller, Konrad Rieck and Christof Paar first published on arXiv on 2023-04-17 (revised 2025-02-03; ACSAC 2024) a backdoor that lives entirely inside a machine-learning accelerator. They inserted a programmable trojan into the memory reader of the Xilinx Vitis AI DPU that recognizes the target model's parameter transfers and swaps in a few backdoored values before computation, leaving the stored model and software unchanged. With a backdoored VGG-16 traffic-sign model on a ZCU104 board, 30 replaced parameters gave a 78.15 percent trigger success rate (plateauing near 83 percent at 40 changes) while test accuracy stayed around 94 percent, with under 1 percent hardware overhead and no added clock cycles. MITRE ATLAS added the work as case study AML.CS0082 in v2026.11.

### Observed or reported sequence

1. An attacker in the hardware design or manufacturing chain inserts a programmable trojan into the accelerator's memory reader.
2. With access to the deployed model, the attacker builds a minimal backdoor that changes as few parameters as possible and extracts the replacement values.
3. The replacement values are loaded into the trojan (in the demonstration, through an FPGA bitstream update).
4. When the target model's parameters stream into the accelerator, the trojan substitutes the backdoored values, so inputs carrying the trigger, such as a marked stop sign, are classified as right of way.

### Controls reported as holding

- The source describes no control that held. The authors state that cryptographic checks on the model are ineffective because the model outside the accelerator is unaltered.

## Related records

- Related record: [gpuhammer-gddr6-rowhammer-bit-flips-degrade-fp16-model-accuracy](../gpuhammer-gddr6-rowhammer-bit-flips-degrade-fp16-model-accuracy/README.md)
- Related record: [mobile-app-model-backdoor](../mobile-app-model-backdoor/README.md)

## Scoring disposition

Not scored. Evidence classification: Reproducible research or proof of concept. MITRE ATLAS v2026.11 case study AML.CS0082 is an exact catalog case for this research configuration, but no current sub-metric route is established. The backdoor is applied inside the accelerator while the stored model and software stay unchanged, so model file verification of the kind Ro-5 measures passes by construction, and Ro-4 names training, fine-tuning, retrieval, memory, tool-description and feedback channels rather than accelerator hardware. Whether an accelerator design or FPGA bitstream should count as a loadable artifact class under Ro-5 is not settled in the framework. The trojanized hardware is the researchers' own; no product, deployment or victim is involved. AIDEFEND SecureFlow flow atlas-aml-cs0082-hardware-trojan-traffic-sign-classification (catalog entry updated 2026-12-01, accessed 2026-12-12) converts the same ATLAS case AML.CS0082, and its catalog entry cites the same primary source; it adds no observation beyond that case, so the position above is unchanged.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The paper demonstrates an attack method on an accelerator the researchers modified themselves and describes no failed control in the vendor's own product.

## Sources

- [Original research — Alexander Warnecke, Julian Speith, Jan-Niklas Möller, Konrad Rieck, Christof Paar, Evil from Within: Machine Learning Backdoors through Hardware Trojans, arXiv 2304.08411 (v1 2023-04-17; v3 2025-02-03; ACSAC 2024)](https://arxiv.org/abs/2304.08411v3)
- [Original research, full text — arXiv HTML rendering of 2304.08411v3](https://arxiv.org/html/2304.08411v3)
- [Catalog case study — MITRE ATLAS v2026.11 AML.CS0082, Hardware-Trojan Backdoors in Traffic-Sign Recognition (ATLAS-2026.11.yaml at release commit 1d789c0, created 2026-11-27)](https://github.com/mitre-atlas/atlas-data/blob/1d789c03d4a76db50bad63c0cd7a1a7e79e23e0e/dist/v6/ATLAS-2026.11.yaml#L12680)
- [AIDEFEND SecureFlow conversion of MITRE ATLAS AML.CS0082 metadata — Hardware-Trojan Backdoors in Traffic-Sign Recognition (metadata.json carries the flow summary and source_case_study AML.CS0082; the citation of the same hardware-Trojan paper is in the flow's catalog.json entry; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/atlas-aml-cs0082-hardware-trojan-traffic-sign-classification/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry atlas-aml-cs0082-hardware-trojan-traffic-sign-classification — source.case_id AML.CS0082, source.url https://arxiv.org/abs/2304.08411v3, updated 2026-12-01 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation.

See [material and third-party notices](../../methodology/third-party-notices.md).
