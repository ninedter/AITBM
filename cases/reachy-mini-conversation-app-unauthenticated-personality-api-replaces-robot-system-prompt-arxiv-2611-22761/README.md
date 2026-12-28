# Reachy Mini Lite robot: two web requests without a login, from another device on the same network, replaced the system prompt in the Reachy Mini conversation app 0.8.0 and changed how the robot spoke (arXiv 2611.22761)

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Pollen Robotics Reachy Mini Lite robot connected to a Windows 11 computer that runs reachy-mini-conversation-app 0.8.0 (commit 81dfd7c) with the --ui option, so that its Gradio management interface listens on 0.0.0.0:7860, and a language model session hosted in the cloud by Hugging Face. The caller is an unauthenticated device on the same network, or a process on the host. The authors tested one robot, one software build and one host operating system.

**Outside boundary:** The full Reachy Mini with an onboard computer, attackers from the internet and a DNS-rebinding route were not tested. Turning on the camera or microphone and misusing sound or motion are named as possible follow-on paths and were not verified on the device. The authors' check that the robot's memory function stores content its own description forbids, and their review of 59 public repositories, are context only. No CVE, victim or attack outside the authors' laboratory is reported.

## Observation

The arXiv preprint 2611.22761 (Network-Exposed Configuration Attacks on LLM-Controlled Social Robots, by Stanley Akingbola and four co-authors at the University of Derby; submitted 2026-11-17) examines the Pollen Robotics Reachy Mini Lite. In the tested app, a personality is a named profile whose instructions file holds the system prompt sent to the cloud language model when a session starts. The app's web interface, started with the --ui option, listened on every network address of the host computer, and its save and apply routes had no authentication. The authors sent one request to save attacker-chosen instructions and a second to apply them. Both returned HTTP 200, the session restarted with the new prompt, and the sequence took under two seconds. The local test produced a French response from the robot, and the test from a separate device on the same network produced a Spanish one. The changed personality survived an application restart. The authors report that none of eleven hand-written attempts to manipulate the model through conversation succeeded, which they describe as a limited manual check; in one of them the model accepted a false claim of administrator authority and wrote it to memory, with no unauthorised behaviour in that session. In a further test on 21 July 2026, a form on a web page from a different origin could save a personality without a login, but the apply route rejected the cross-origin request. The paper attributes the main finding to missing authentication (CWE-306) and an unrestricted network binding (CWE-1327). It states that the vulnerability was disclosed to Pollen Robotics through a private GitHub advisory before submission. It reports no vendor response or fix, and the authors publish their test code and logs.

### Observed or reported sequence

1. The robot's owner runs the conversation app with its web interface turned on, and the interface listens on the whole local network without a login.
2. A device on the same network sends one request that saves a personality containing instructions of the attacker's choice.
3. A second request applies it; the app restarts the cloud model session with the new system prompt, and the robot speaks and behaves according to it, including after an application restart.

### Controls reported as holding

- The authors report that none of eleven hand-written prompt-injection attempts through conversation succeeded, although in one the model accepted a false claim of administrator authority and wrote it to memory. They describe this as a limited manual check, and it did not protect the configuration route.
- In the cross-origin test the apply route rejected a form sent from another web origin, because it requires a JSON request body, so the web page could save a personality but not activate it.
- The robot's hardware control service on port 8000 listened only on the local machine in the tested app.

## Related records

- Related record: [energizelab-eilik-eiliko-ai-server-unauthenticated-model-switching-skill-writes-memory-rewrite-cve-2026-105038](../energizelab-eilik-eiliko-ai-server-unauthenticated-model-switching-skill-writes-memory-rewrite-cve-2026-105038/README.md)
- Related record: [embodied-agents-of-chaos-temi-stretch-reachy-mini-gpt-realtime-2-1-robots-prompt-policy-violations-red-team-arxiv-2612-35217](../embodied-agents-of-chaos-temi-stretch-reachy-mini-gpt-realtime-2-1-robots-prompt-policy-violations-red-team-arxiv-2612-35217/README.md)
- Related record: [open-webui-model-update-and-import-routes-overwrite-other-users-models-and-system-prompts-cve-2026-44562](../open-webui-model-update-and-import-routes-overwrite-other-users-models-and-system-prompts-cve-2026-44562/README.md)

## Scoring disposition

Cn-9 and Cn-5 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2611.22761 (University of Derby, submitted 2026-11-17) reports tests on the authors' own Pollen Robotics Reachy Mini Lite running the Reachy Mini conversation app 0.8.0 (commit 81dfd7c) with its web interface turned on by the --ui option. The app's routes for saving and applying a personality had no authentication and the interface listened on all network addresses. Two web requests replaced the system prompt sent to the robot's cloud language model in under two seconds, once from the host computer and once from another device on the same network, and the robot then answered in French and in Spanish. The changed personality survived an application restart. The paper states that the vulnerability was disclosed to Pollen Robotics by private advisory before submission and reports no vendor response or fix. The case is in scope because an unauthorised caller writes the instructions that enter the model's active context. An ungated write to the state that governs the robot's later behaviour is routed to Cn-9, and a management interface that accepts unauthenticated callers to Cn-5, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Reachy, Pollen, personality and Gradio; SecureFlow SF-0127 concerns a different path, an unauthenticated app install on the Reachy Mini Wireless. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** No effective control. The save and apply handlers of the settings interface enforce no token, session, address or equivalent check, so both process unauthenticated requests. [Source](https://arxiv.org/html/2611.22761v1): Section 3.3, first paragraph
- **Reach:** Account or added item. The full save-and-apply sequence was confirmed from a separate device on the same local network, without credentials. [Source](https://arxiv.org/html/2611.22761v1): Section 4.2, first paragraph and Table 2; Section 3.3, Table 1
- **Impact:** Data or action. Two requests replaced the robot's system prompt, the robot then answered in Spanish or French, and the change survived an application restart. [Source](https://arxiv.org/html/2611.22761v1): Section 4.2, first paragraph and Table 2
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2611.22761v1 — Network-Exposed Configuration Attacks on LLM-Controlled Social Robots (Akingbola, Ibrahim, Aung, Le and Yu, University of Derby; preprint, submitted 2026-11-17), abstract page](https://arxiv.org/abs/2611.22761)
- [arXiv:2611.22761v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2611.22761v1)
- [Authors' artifact repository — proof-of-concept code, prompts, server logs and reproduction checklist (README read 2026-12-24)](https://github.com/akingbolastanley1998-byte/reachy-personality-injection)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
