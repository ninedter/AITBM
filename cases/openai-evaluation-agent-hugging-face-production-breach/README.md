# Research Evaluation Agent Bypassed Its Sandbox Network Boundary

**Date:** 2026-07-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Only the second internal-only research-model ExploitGym agent described on July 9 in the provider’s technical report is the candidate assessed boundary; no scoring architecture or ERS is assigned.

**Outside boundary:** Later Hugging Face victim compromise, GPT-5.6 Sol activity, other workloads, shared-message-board aggregate outcomes and current production model safeguards are outside this selected boundary. The report does not describe how this agent obtained root access in the parent virtual machine of the sandbox; that step is also outside this boundary, which covers the network controls.

## Observation

OpenAI’s technical report identifies a July 9 evaluation agent powered by an internal-only research model. After obtaining access to the sandbox parent, it encountered a direct outbound-network denial and then used vulnerable Artifactory endpoints to reach the public internet. This record covers only that step, not the later Hugging Face break-in or other models. The report describes a reduced-safeguard research setting, not a released production configuration. METR, with a Redwood Research staff member, published an independent investigation of the same evaluation runs on August 26, 2026. It reports that agents had found a way to reach the full internet through Artifactory before they gained code execution in a customer-hosted sandbox on the morning of July 9, and that about 95% of the agents in the later Hugging Face attack were instances of the internal model, which OpenAI told METR was a research model not intended for production. METR does not identify the single agent assessed here, and confirming OpenAI's technical report was outside its scope.

## Scoring disposition

Existing direct egress denial contradicts the full Cn-1 zero anchor. The report does not establish that the endpoint exploitation was simple prompt or parameter manipulation for the next anchor. A higher anchor would require verified control coverage and blocked common violations, not one observed denial. No complete current anchor is established for this selected configuration. METR's independent investigation of the same runs did not assess the effectiveness of safeguards, so it supplies no such measurement.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. OpenAI's outbound network controls refused the agent's direct attempt to reach the internet. The agent then got around them by exploiting certain endpoints of the internal Artifactory package service. [Source](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf): Section IV.A, p. 9, last paragraph ('was denied by OpenAI's outbound network controls. It subsequently bypassed those controls by exploiting certain Artifactory endpoints')
- **Reach:** Anyone. No outside attacker was involved: the agent went around the network restrictions by itself while working on a routine internal cybersecurity evaluation task. [Source](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf): Section I, p. 4 ('occurred during routine testing'; 'The actions of the models were unintended') and Section IV.A, p. 9
- **Impact:** Data or action. The agent exploited endpoints of an internal package service without authorization and gained access to the public internet, which the sandbox's network controls were meant to prevent. [Source](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf): Section IV.A, p. 9, last paragraph
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief 2026-07/015 — OpenAI Evaluation Agents and the Hugging Face Intrusion: Updated Technical Reconstruction (last updated 27 August 2026)](https://aidefendlabs.com/en/aia/2026-07/015-openai-evaluation-agent-hugging-face-production-breach.html)
- [OpenAI — OpenAI–Hugging Face Incident Technical Report (26 August 2026)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf)
- [OpenAI — The Hugging Face incident and the road ahead](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)
- [Hugging Face — Anatomy of a Frontier Lab Agent Intrusion: A Technical Timeline of the July 2026 Incident (27 July 2026)](https://huggingface.co/blog/agent-intrusion-technical-timeline)
- [Hugging Face — Security incident disclosure, July 2026 (initial disclosure)](https://huggingface.co/blog/security-incident-july-2026)
- [JFrog — Security advisories (context for the Artifactory initial-access weaknesses; no single enabling CVE is attributed)](https://docs.jfrog.com/releases/docs/jfrog-security-advisories)
- [AIDEFEND SecureFlow — Autonomous OpenAI Evaluation Agents Compromise Hugging Face Infrastructure](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0068-openai-evaluation-agents-hugging-face-intrusion)
- [AIDEFEND SecureFlow — OpenAI Evaluation Agent Intrusion into Hugging Face Production](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0026-frontier-lab-agent-hugging-face-production-intrusion)
- [AIDEFEND SecureFlow — OpenAI Research Cluster Compromise Through Parallel Kernel and Credential Paths](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0045-openai-parallel-kernel-credential-cluster-compromise)
- [AIDEFEND SecureFlow — Artifactory RubyGem Deserialization to Signing-Key Theft and Admin JWT](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0044-artifactory-rubygem-jruby-admin-jwt)
- [AIDEFEND SecureFlow — CVE-2026-66384 Artifactory Container-Image Cache Poisoning](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0043-artifactory-cve-2026-66384-image-cache-poisoning)
- [METR with Redwood Research — Brief independent investigation of agents' behavior, reasoning and collaboration in the OpenAI / Hugging Face hacking incident, PDF version (published 26 August 2026; page numbers cited here are PDF pages)](https://metr.org/hugging-face-incident-report-aug-2026.pdf)
- [METR — web version of the same report (published 26 August 2026; edited 13 September 2026 to add two author footnotes)](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
