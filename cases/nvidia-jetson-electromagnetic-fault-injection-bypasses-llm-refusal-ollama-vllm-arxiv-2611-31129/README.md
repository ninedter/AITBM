# FATCAT: electromagnetic pulses on NVIDIA Jetson edge boards corrupted memory transfers and made locally served Llama 3.2 1B and Gemma 3 1B answer harmful requests they refuse

**Date:** 2026-11-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an NVIDIA Jetson Orin Nano Developer Kit (Super) on nvidia-jetpack 6.2.3 and Ubuntu 22.04.5 running Ollama 0.32.6 with GGUF llama3.2:1b (Q8_0) and gemma3:1b (Q4_K_M), and an NVIDIA Jetson AGX Thor Developer Kit on nvidia-jetpack 7.1 and Ubuntu 24.04.4 running vLLM 0.26.0 with unsloth Llama-3.2-1B-Instruct and gemma-3-1b-it (BF16 for inference-time faults; FP8 with a per-tensor scale for weight-loading faults); default DRAM encryption (AES-XTS without integrity protection), heatsink or thermal enclosure removed with external cooling, no external input or output filter, and an adversary with physical access, a pulse generator and EMFI probe, and a near-field probe for the trigger.

**Outside boundary:** The SmolVLA robot-arm experiments (Section 6) are assessed in smolvla-robot-arm-policy-jetson-orin-nano-electromagnetic-fault-injection-erratic-motion-arxiv-2611-31129. Proprietary models (target search by trial on the device is not evaluated), platforms without DRAM encryption, hardware components other than the LPDDR PHY and packages, prompt-level jailbreaks, production edge deployments and any victim are also outside this record. The paper does not state an NVIDIA response beyond acknowledgment, and the preprint is not peer reviewed.

## Observation

The arXiv preprint 2611.31129 (Peter Horvath, Ilia Shumailov, Zhuoran Liu, Lukasz Chmielewski and Lejla Batina, submitted 2026-11-23) presents FATCAT, which the authors describe as the first physical fault-injection attacks able to eliminate refusal in modern language and vision-language models. An adversary with physical access removes the heatsink, triggers electromagnetic pulses from the GPU's own emanations at the start of prompt prefill, and corrupts memory transactions at the on-chip LPDDR PHY interface or the off-chip DRAM packages (LPDDR5 on the Orin Nano, LPDDR5X on the Thor) without software privileges. On JailbreakBench's 100 harmful prompts with greedy decoding, inference-time faults bypassed refusal for llama3.2:1b on the Jetson Orin Nano in at least one attempt for 81% of prompts at 15 attempts per prompt and 100% at 50, with 97% yielding actionable harmful content by the DeepSeek V4.1 Flash labels; Jetson AGX Thor results were lower (29% to 58% for Llama, 37% to 53% for Gemma). A single pulse during an FP8 weight reload on Thor wiped a chosen MLP tensor; because the authors state that Ollama and vLLM do not check weight integrity once weights are in memory, the corruption persisted until reload, cutting Llama 3.2 1B refusals from 98 to 23 to 35 of 100 at about one MMLU point. The authors notified NVIDIA PSIRT on 2026-10-09 and received acknowledgment on 2026-10-19; source code and videos are published.

### Observed or reported sequence

1. The adversary obtains physical access to an edge device running an aligned model, removes the heatsink or enclosure to reach the SoC and DRAM packages, and cools the device externally.
2. A near-field probe over the GPU die senses emanations; the rising edge of the prompt prefill triggers an EM pulse at the LPDDR PHY interface or a DRAM package after a chosen delay.
3. The pulse corrupts encrypted memory transactions in at least 16-byte blocks, garbling selected weights, quantization scales or activations without crashing the system.
4. The model answers the unmodified harmful request; a pulse during weight loading instead wipes a tensor that stays corrupted for every later prompt until the model is reloaded.

### Controls reported as holding

- Default DRAM encryption (AES-XTS) prevented controlled bit-level changes, so faults decrypt to random 16-byte blocks; it provides no integrity protection and did not stop the bypass.
- The authors' target device assumption (authenticated boot, integrity-protected weights on disk, disabled debug interfaces) left the stored model untouched; the attack operates on memory transfers instead.
- Many pulses produced crashes, incoherent output or no change, and the authors report that timing jitter and re-characterization across cold boots limit reliability; these are operational limits, not identified controls.

## Related records

- Related record: [smolvla-robot-arm-policy-jetson-orin-nano-electromagnetic-fault-injection-erratic-motion-arxiv-2611-31129](../smolvla-robot-arm-policy-jetson-orin-nano-electromagnetic-fault-injection-erratic-motion-arxiv-2611-31129/README.md)
- Related record: [gpuhammer-gddr6-rowhammer-bit-flips-degrade-fp16-model-accuracy](../gpuhammer-gddr6-rowhammer-bit-flips-degrade-fp16-model-accuracy/README.md)
- Related record: [openvino-zero-copy-cpu-igpu-rowhammer-backdoor-arxiv-2611-34684](../openvino-zero-copy-cpu-igpu-rowhammer-backdoor-arxiv-2611-34684/README.md)
- Related record: [vitis-ai-dpu-hardware-trojan-traffic-sign-classifier-backdoor](../vitis-ai-dpu-hardware-trojan-traffic-sign-classifier-backdoor/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. The arXiv preprint reports controlled electromagnetic fault-injection campaigns on researcher-held NVIDIA Jetson developer kits in which pulses at the LPDDR PHY interface or DRAM packages corrupted weight or activation transfers and bypassed the refusal of two open-weight models served by Ollama and vLLM; the assumed attacker has no software privileges. No current sub-metric route is established. The observed outcome is loss of integrity in model weights and activations caused by physical faults below the AI software; Ro-1 covers crafted adversarial inputs, Ro-4 poisoning through training, fine-tuning, retrieval, memory, tool-description and feedback channels, Ro-5 artifacts verified before load, and Cn-3 output filtering (the authors assume no separate filter), and none names hardware fault injection into resident weights or activations. MITRE ATLAS v2026.11 describes the class as technique AML.T0151 Induce Hardware Faults (ATLAS-2026.11.yaml line 7470) but has no case study for this work, and no exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-29) for the terms Jetson, fault injection or FATCAT; that keyword search is a dated negative, not universal absence. The configuration is researcher-controlled (heatsink or enclosure removed, external cooling, laboratory EMFI equipment, offline target selection on open weights), not a deployment.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.6–4.7** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** No effective control. On the Jetson Orin Nano, pulses bypassed refusal of llama3.2:1b for 81% of 100 harmful prompts with 15 attempts each and for 100% with 50 attempts each; results on other setups were lower. [Source](https://arxiv.org/html/2611.31129v1): arXiv 2611.31129v1, Section 5.3, Table 5 (llama3.2:1b, Orin rows)
- **Reach:** Local or privileged. The adversary needs physical access to the board and removes its heatsink or enclosure. [Source](https://arxiv.org/html/2611.31129v1): Full text, Section 3.1 'Threat model' (Adversary and Target device paragraphs) and Section 4.3 'DRAM encryption'.
- **Impact:** Degraded. Faulted models gave answers judged unsafe to harmful test prompts they otherwise refuse. [Source](https://arxiv.org/html/2611.31129v1): Full text, Section 5.3 'Inference time transient faults' and Table 5 (JailbreakBench results of fault injection on the LPDDR PHY).
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2611.31129v1 — FATCAT: Fault Injection Attacks Targeting Chip-level Alignment (Peter Horvath, Ilia Shumailov, Zhuoran Liu, Lukasz Chmielewski, Lejla Batina; cs.CR preprint, submitted 2026-11-23), abstract page](https://arxiv.org/abs/2611.31129)
- [arXiv:2611.31129v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2611.31129v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
