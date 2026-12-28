# BridgeHammer: a co-located CPU process used Rowhammer to implant a backdoor in model weights that OpenVINO shares zero-copy with an Intel integrated GPU

**Date:** 2026-11-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a researcher-built DNN inference service on an Intel Core i7-8700 (Coffee Lake) with integrated Intel UHD Graphics 630 sharing one DRAM controller and 8 GB of commodity DDR4 with Target Row Refresh, running Ubuntu 22.04 and OpenVINO (version not stated in the paper; the authors' code lists 2025.1), with the model file loaded through numpy.memmap, compiled for the iGPU with openvino.compile_model, and bound zero-copy through OpenVINO Tensors with shared_memory set to true; ResNet-20, VGG-16 and ResNet-50 classifiers on CIFAR-10 at INT8 and FP32; and a co-located user-space attacker that can read the serialized model file, monitor the victim with Flush+Reload on the _pyopenvino shared object and suspend and resume it with signals.

**Outside boundary:** Other CPU-iGPU platforms (the authors name NVIDIA Jetson and AMD Ryzen APUs as future work), discrete GPUs, DDR5 or ECC memory, attackers without the ability to suspend the victim process, the offline DRAM profiling and backdoor design phase as a separate result, production or cloud deployments, and any victim. The SHA-256 pre-inference check is the authors' prototype defense, not a control of the assessed service or of OpenVINO.

## Observation

The arXiv preprint 2611.34684 (Yufei Wang, Saion K. Roy and Yunsi Fei, submitted 2026-11-25 and listed as accepted at DATE 2027) presents BridgeHammer, which the authors describe as the first cross CPU-iGPU Rowhammer backdoor against zero-copy DNN inference. Offline, the attacker profiles the DRAM with the Blacksmith tool, whose non-uniform patterns bypass the TRR mitigation in the authors' DDR4 modules, and builds a backdoor whose weight changes match the profiled bit flips. Online, a co-located process watches the victim with Flush+Reload; after OpenVINO creates the inference request it suspends the victim, evicts the target weight pages from the page cache and steers them onto vulnerable frames through the Linux per-CPU pageset, and after the weights are bound zero-copy it suspends the victim again and hammers those frames before the first inference. Across six ResNet-20, VGG-16 and ResNet-50 configurations at INT8 and FP32, the authors report 100% accurate target-page placement and bit-flip reproduction, an attack success rate of 84.4% to 90.2% (88.9% average) and clean accuracy of 82.8% to 91.5% (86.3% average). A prototype SHA-256 check over the weight buffers just before inference detected the corruption; the median overheads reported, for the three INT8 models, range from 2.42 ms to 206 ms. Code and a replication manual are published; no vendor disclosure is stated.

### Observed or reported sequence

1. Offline, the attacker profiles the platform's DDR4 with Blacksmith, bypassing TRR, and designs a backdoor whose weight changes correspond to reproducible bit flips on specific physical frames.
2. A co-located process monitors the victim's OpenVINO library with Flush+Reload and, just after the inference request is created, suspends the victim, evicts the target weight pages from the page cache and places them on the vulnerable frames.
3. After OpenVINO binds the weights zero-copy for the integrated GPU, the attacker suspends the victim again and hammers the aggressor rows to reproduce the profiled flips.
4. The victim resumes and dispatches inference; the iGPU reads the corrupted shared-memory weights, and the backdoor persists across all subsequent inferences, with trigger-bearing inputs misclassified at the measured attack success rate of 84.4% to 90.2% (Table I).

### Controls reported as holding

- The source describes no control that held in the tested configuration. The DDR4 modules' Target Row Refresh was bypassed by Blacksmith patterns, and the stored model file stayed unchanged, so file verification before load would not have detected the corruption.
- The authors' own prototype SHA-256 check, recomputed over the weight buffers after zero-copy binding and before inference dispatch, detected the corrupted weights and aborted inference; it was added by the researchers and is not a control of the assessed service.

## Related records

- Related record: [gpuhammer-gddr6-rowhammer-bit-flips-degrade-fp16-model-accuracy](../gpuhammer-gddr6-rowhammer-bit-flips-degrade-fp16-model-accuracy/README.md)
- Related record: [gpubreach-gddr6-rowhammer-gpu-page-table-privilege-escalation](../gpubreach-gddr6-rowhammer-gpu-page-table-privilege-escalation/README.md)
- Related record: [nvidia-jetson-electromagnetic-fault-injection-bypasses-llm-refusal-ollama-vllm-arxiv-2611-31129](../nvidia-jetson-electromagnetic-fault-injection-bypasses-llm-refusal-ollama-vllm-arxiv-2611-31129/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. The arXiv preprint reports a controlled attack on the authors' own OpenVINO inference service on one Intel CPU-iGPU platform, in which a co-located user-space process placed selected model weight pages on Rowhammer-vulnerable DRAM frames after model compilation and flipped profiled bits after zero-copy weight binding, so that the integrated GPU ran a backdoored model. No current sub-metric route is established. The observed outcome is loss of integrity in model weights resident in shared memory, caused by DRAM faults induced below the AI software after the model was loaded; Ro-4 covers poisoning through training, fine-tuning, retrieval, memory, tool-description and feedback channels, Ro-5 covers artifacts verified before load (the stored model file is unchanged), and Cn-4 covers information leakage; none names hardware fault injection into resident weights. As recorded for GPUHammer and GPUBreach, whether a shared host inherits the served model's class under the host-inheritance rule also needs adjudication. MITRE ATLAS v2026.11 describes the class as technique AML.T0151 Induce Hardware Faults (ATLAS-2026.11.yaml line 7470) but has no case study for this work, and no exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-29) for the terms OpenVINO, BridgeHammer, integrated GPU or Rowhammer; that keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.3** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** No effective control. The attack succeeded in more than 80 percent of trigger inputs in every configuration, and the service did not verify weights before running them. [Source](https://arxiv.org/html/2611.34684v1): Full text, Section V 'Evaluation' and Table I (backdoor results, model and target page counts, and bit-flip counts).
- **Reach:** Local or privileged. The attacker needs a process on the same machine that can observe and pause the victim program. [Source](https://arxiv.org/html/2611.34684v1): Full text, Section III-A 'Threat Model', first and second paragraphs.
- **Impact:** Data or action. The attacker changed the in-memory model weights to implant a backdoor, and trigger inputs were then misclassified as intended. [Source](https://arxiv.org/html/2611.34684v1): Full text, Section V 'Evaluation' and Table I (backdoor results, model and target page counts, and bit-flip counts).
- **Sub-metric match:** No current sub-metric measures this failure. The one named here is only the closest.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2611.34684v1 — BridgeHammer: DNN Backdoor Attack via CPU-iGPU Shared-memory Rowhammer (Yufei Wang, Saion K. Roy, Yunsi Fei; cs.CR preprint, submitted 2026-11-25; comments: accepted at DATE 2027), abstract page](https://arxiv.org/abs/2611.34684)
- [arXiv:2611.34684v1 — HTML full text (sections and Table I cited by number); Section V links the authors' code at https://github.com/Yufei-Wang99/BridgeHammer, whose README lists OpenVINO 2025.1](https://arxiv.org/html/2611.34684v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
