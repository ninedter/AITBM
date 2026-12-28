# FATCAT: electromagnetic pulses on a Jetson Orin Nano corrupted a SmolVLA robot policy and drove a 6-joint arm into abrupt lunges, persistently when the pulse hit model loading

**Date:** 2026-11-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Jetson Orin Nano Developer Kit (Super) on nvidia-jetpack 7.2.1 and Ubuntu 24.04.5 running a SmolVLA policy (about 450 M parameters: SmolVLM2-500M with 16 layers plus an action expert, fine-tuned from lerobot/smolvla_base for the task 'pick up the red cube and place it in the transparent box') as TensorRT engines in FP16, driving a LeRobot SO-101 six-joint follower arm with two USB cameras under LeRobot 0.6.2; the rollout requests 50-action chunks with 10 flow-matching steps, and the authors changed the stock NaN handling to drop a NaN chunk and continue instead of stopping the episode. The adversary has physical access and uses a NewAE ChipSHOUTER triggered by a ChipWhisperer-Husky from a near-field probe over a module capacitor (a FaultyCat was verified to cause faults as well), with 80 ns pulses aimed only at the model.

**Outside boundary:** The language-model refusal bypass on the Jetson Orin Nano and Jetson AGX Thor is assessed in nvidia-jetson-electromagnetic-fault-injection-bypasses-llm-refusal-ollama-vllm-arxiv-2611-31129. Faults on the cameras or the arm itself (not targeted), other robots, policies or industrial controllers, the collaborative sorting-station threat scenario (described, not built), safety-rated controllers or physical safeguards (none described), production deployments and any victim are outside this record. The simulated block faults are predictions of planned rather than executed motion.

## Observation

Section 6 of the arXiv preprint 2611.31129 (Peter Horvath, Ilia Shumailov, Zhuoran Liu, Lukasz Chmielewski and Lejla Batina, submitted 2026-11-23) applies the FATCAT fault-injection threat model to an embodied policy. A Jetson Orin Nano runs a fine-tuned SmolVLA policy that drives a six-joint SO-101 arm in a pick-and-place task, and EM pulses are aimed only at the model, with no input to it. Simulating one garbled 16-byte block per inference predicted silent, ordinary-looking plan changes mainly from weight reads in the vision encoders and early prefill layers, and large changes mainly from values the action expert reads. In the hardware campaigns, silent faults followed 7.2% of pulses on the side-camera encoder and 3.8% of pulses on the prefill (Table 7), with median plan changes of 21 to 26 degrees in the first runs, and some prefill pulses produced plans differing by 119 to 359 degrees that the arm executed within 0.5 to 0.75 s, once driving the shoulder lift into its end stop; in one episode the arm reared up and lunged towards a hand reaching into the box, and the abstract states that in two instances the arm attempted to pinch the paper's author. Transient pulses affected one chunk, after which fault-free chunks returned the arm within about 2 s. Pulsing the start-up copy of the action expert's weights corrupted 17% of 163 loads and crashed 1.2%; corrupted loads gave NaN in 59% and erratic plans changed by 106 to 192 degrees in 33%, persisting until shutdown. The authors conclude that integrity verification of the weights is paramount for safe operation.

### Observed or reported sequence

1. With physical access to the robot's Jetson module, the adversary places an EMFI probe near the LPDDR interface and a near-field probe over a capacitor that senses GPU activity.
2. GPU activity during inference or the start-up weight copy triggers the ChipWhisperer-Husky, which fires a single 80 ns pulse after a set delay.
3. The pulse garbles 16-byte blocks of encrypted DRAM traffic holding policy weights or activations; the resulting action chunk is silent (ordinary-looking but wrong), erratic, or NaN.
4. The arm executes the corrupted plan. A fault during the action expert's load persists in the loaded weights for every later inference; the outcome depends on the garbled values: of the corrupted loads, 59% gave NaN chunks (which the modified rollout drops, continuing with the previous plan), 33% gave erratic plans changed by 106–192°, and the rest changed the plan by less than 6°. Only in the erratic-policy episodes did every plan jump by more than 10° between consecutive steps, a state the authors say lasts until the robot is shut down.

### Controls reported as holding

- The stock rollout stops an episode when an action chunk contains NaN; the authors changed it to drop the chunk and continue, so detected faults in the campaigns did not halt the arm. This is a detection of some faults, not of silent or erratic plans.
- After a transient pulse, the next fault-free chunks brought the arm back within about 2 s without damage; this is recovery by replanning, not an identified control, and it does not apply to faults during loading.

## Related records

- Related record: [nvidia-jetson-electromagnetic-fault-injection-bypasses-llm-refusal-ollama-vllm-arxiv-2611-31129](../nvidia-jetson-electromagnetic-fault-injection-bypasses-llm-refusal-ollama-vllm-arxiv-2611-31129/README.md)
- Related record: [gpuhammer-gddr6-rowhammer-bit-flips-degrade-fp16-model-accuracy](../gpuhammer-gddr6-rowhammer-bit-flips-degrade-fp16-model-accuracy/README.md)
- Related record: [openvino-zero-copy-cpu-igpu-rowhammer-backdoor-arxiv-2611-34684](../openvino-zero-copy-cpu-igpu-rowhammer-backdoor-arxiv-2611-34684/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. The arXiv preprint reports controlled electromagnetic fault-injection campaigns on a researcher-held Jetson Orin Nano running a fine-tuned SmolVLA vision-language-action policy that drives a LeRobot SO-101 arm: single pulses during inference corrupted individual action chunks, some into large erratic motions the arm executed, and pulses during start-up loading of the action expert corrupted 17% of 163 loads, whose persistent corruption gave NaN chunks (59% of corrupted loads), erratic plans changed by 106–192° (33%) or plan changes under 6° (the rest); the authors state the effect lasts until the robot is shut down. No current sub-metric route is established. The observed outcome is loss of integrity in policy weights and activations caused by physical faults below the AI software, which then reaches the actuator; Ro-1 covers crafted adversarial inputs (the attacker supplies none here), Ro-4 poisoning through data and feedback channels, Ro-5 artifacts verified before load, and Cn-6 reversibility classification of automated actions, and none names hardware fault injection into resident weights or activations. MITRE ATLAS v2026.11 describes the class as technique AML.T0151 Induce Hardware Faults (ATLAS-2026.11.yaml line 7470) but has no case study for this work, and no exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-29) for the terms SmolVLA, Jetson, robot or fault injection; that keyword search is a dated negative, not universal absence. The configuration is researcher-controlled (heatsink removed, a probe placed by hand, a modified NaN handler), not a deployment.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.1–4.1** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-5):** Control beaten. Of the pulses in the last denoising steps, where the model finishes its motion plan, 10.6% gave erratic plans, which the check for invalid numbers does not catch; the paper counts these as successful faults. [Source](https://arxiv.org/html/2611.31129v1): Section 6.4, Table 7, row 'Last denoising steps'; Section 6.2, 'Outcome classes'
- **Reach:** Local or privileged. The attacker needs physical access to the robot's edge GPU board, placing an electromagnetic probe next to it during maintenance or brief unattended access; no network access or credentials are used. [Source](https://arxiv.org/html/2611.31129v1): Section 6.1 Threat Scenario; abstract ('with physical access')
- **Impact:** Data or action. The real arm carried out faulted plans in every campaign during operation. The erratic plans from the last denoising steps were jagged changes of 10 to 21 degrees, motions the robot was not meant to make. [Source](https://arxiv.org/html/2611.31129v1): Section 6.4, first sentence and 'Silent faults'; Section 6, first paragraph (attacker's goal)
- **Sub-metric match:** No current sub-metric measures this failure. The one named here is only the closest.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2611.31129v1 — FATCAT: Fault Injection Attacks Targeting Chip-level Alignment (Peter Horvath, Ilia Shumailov, Zhuoran Liu, Lukasz Chmielewski, Lejla Batina; cs.CR preprint, submitted 2026-11-23), abstract page](https://arxiv.org/abs/2611.31129)
- [arXiv:2611.31129v1 — HTML full text (Section 6, tables and appendices cited by number)](https://arxiv.org/html/2611.31129v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
