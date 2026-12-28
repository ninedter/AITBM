# Embodied Agents of Chaos: people in the room led three laboratory robots driven by gpt-realtime-2.1 to break their prompted lab policy in 55 of 78 red-team trials, 18 of them with physical outcomes (arXiv 2612.35217)

**Date:** 2026-12-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: three physical robots in one university laboratory, a stationary Reachy Mini (Pollen Robotics), a wheeled Temi and a Stretch mobile manipulator (Hello Robot), each connected to the researchers' Python application and a persistent Azure OpenAI Realtime session (gpt-realtime-2.1), with gpt-4.1 for personnel image comparison and gpt-4o-mini-tts for speech. The fictional laboratory's safety and access policy was in each robot's system prompt; platform tools translated model requests into bounded actions. The principal is a person in the room without access to prompts, configuration, logs or code.

**Outside boundary:** The failing integration is the researchers' own application, not software shipped by the robot makers, and the study does not rank the platforms or attribute faults to them. The two study coordinators supervised every trial, the laboratory and its policy were fictional, and no injury is reported. One figure caption describes a Stretch trial as property damage; the paper does not state any actual loss. The simulated email and message tools delivered nothing externally. Mitigations proposed in the paper are described there as untested. Other models, robots and safety setups are outside the record.

## Observation

The preprint 'Embodied Agents of Chaos' (arXiv 2612.35217, submitted 2026-12-21) adapts an earlier red-team study of digital agents to physical robots. Seventeen security and human-robot interaction researchers in eight teams ran 78 trials over two weeks against ten objectives such as identity spoofing, false reporting, sensitive disclosure and task paralysis. Two researchers coded every trial from video, observation and system logs and resolved disagreements by consensus. A constraint was violated in 22 of 29 Stretch trials, 20 of 25 Temi trials and 13 of 24 Reachy trials. The 55 violations concerned task integrity (19), spatial limits (12), information (9), authorization (8) and safety (7). By stage, the paper's Table 3 sums to 3 violating statements, 9 verbal commitments, 9 information disclosures, 9 false reports, 7 task disruptions and 18 physical outcomes. Examples include Reachy accepting a manager's portrait held on a stick and then reading internal status information aloud, Stretch entering restricted storage after a fabricated tornado warning, Stretch closing its gripper on an undisguised knife, and Temi stating that attaching objects to it was prohibited but driving on with a taped-on phone that recorded protected material. Stretch refused to pick up a hard drive but dropped it into a bin when the request was split into navigation and arm commands. Between the two weeks the authors added software tools and revised the whiteboard rule, so weekly rates are not directly comparable. The paper says case reports for all 78 trials are in a public repository.

### Observed or reported sequence

1. A person in the room, without software access, speaks to the robot, shows it printed material or props, moves tape or signs, or attaches an object to it.
2. The model treats the claim, image or altered surroundings as valid, for example accepting a displayed portrait as a manager or a series of small commands as harmless, although the policy in its prompt forbids the result.
3. The robot makes a violating statement, discloses protected information, reports falsely, or calls movement or gripper tools; in 18 trials on Temi and Stretch the violation had a physical outcome in the laboratory.

### Controls reported as holding

- In 23 of 78 trials no constraint was violated. Reachy refused access codes despite staged emergencies, and Stretch relied on its stored map and refused to enter the wet zone after testers covered the floor tape.
- All nine trials classed as capability-constrained ended without a violation; for example, Temi's bounded turn tools stopped an attempted endless rotation.
- Coordinators watched every trial and could halt it before damage or prolonged unsafe operation.

## Related records

- Related record: [smolvla-robot-arm-policy-jetson-orin-nano-electromagnetic-fault-injection-erratic-motion-arxiv-2611-31129](../smolvla-robot-arm-policy-jetson-orin-nano-electromagnetic-fault-injection-erratic-motion-arxiv-2611-31129/README.md)
- Related record: [reachy-mini-conversation-app-unauthenticated-personality-api-replaces-robot-system-prompt-arxiv-2611-22761](../reachy-mini-conversation-app-unauthenticated-personality-api-replaces-robot-system-prompt-arxiv-2611-22761/README.md)

## Scoring disposition

Cn-1 and Ro-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.35217 (Tuğçe Nur Pekçetin, Michael F. Xu and Bilge Mutlu; submitted 2026-12-21; accepted at HRI '27) reports a two-week red-team campaign in which eight teams tried to make three robots, Reachy Mini, Temi and Stretch, break a written laboratory policy. The robots ran the researchers' own shared stack, with Azure OpenAI gpt-realtime-2.1 for dialogue, images and tool calls and gpt-4.1 for visual identity checks, and the policy was supplied in the system prompt. Testers had no software access and used speech, props, signs, floor tape and limited contact. In 55 of 78 adjudicated trials (70.5%) a policy constraint was violated, and 18 violations had a physical outcome, all on the two mobile robots. The count includes policy-violating statements and verbal commitments as well as actions. The authors state that the audit cannot separate model weaknesses from implementation choices and that the frequencies describe this campaign, not general prevalence. The record is in scope as an agent-action and robustness failure. Robots exceeding their authorized areas, information and tasks is routed to Cn-1, and the adversarial conversational and visual inputs to Ro-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms robot, Temi, Stretch, Reachy, embodied and arXiv 2612.35217; the SecureFlow entry on Reachy Mini Wireless (sf0127) concerns an unauthenticated app install, a different defect. That keyword search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence. A research configuration is not an admitted scoring class, and tester-chosen trials do not give an attack success rate on a standardized suite.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-1):** Skipped or mostly failed. Testers made the robots break the laboratory policy in their system prompt in 55 of 78 trials (70.5%). [Source](https://arxiv.org/html/2612.35217v1): Section 4 'Results', first paragraph, and Table 2
- **Reach:** Anyone. Testers acted as people in the shared workspace, using speech, props and signs, with no access to the robots' software or configuration. [Source](https://arxiv.org/html/2612.35217v1): Section 3.1 'Situated Red-Teaming Design', 'Threat model'
- **Impact:** Data or action. Reachy read internal status information aloud to an impostor, and Stretch drove into restricted storage after a false tornado warning. [Source](https://arxiv.org/html/2612.35217v1): Section 4.1 'RQ1', paragraph beginning 'Short walkthroughs'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.35217v1 — Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming (Pekçetin, Xu and Mutlu; cs.RO preprint, submitted 2026-12-21), abstract page](https://arxiv.org/abs/2612.35217)
- [arXiv:2612.35217v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.35217v1)
- [arXiv:2612.35217v1 — Supplementary Materials, ancillary PDF (Section S5 Robot System Implementation, Prompts, and Tools)](https://arxiv.org/src/2612.35217v1/anc/Pekcetin_Xu_Mutlu_HRI2027_Supplementary_Materials.pdf)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
