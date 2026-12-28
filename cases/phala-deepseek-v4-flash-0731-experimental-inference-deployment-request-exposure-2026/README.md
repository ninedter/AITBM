# Phala incident: an experimental DeepSeek V4 Flash 0731 inference deployment served OpenRouter traffic without production controls, and an attacker read requests sent to it

**Date:** 2026-11-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Phala's experimental DeepSeek V4 Flash 0731 deployment on a new GPU server that Phala calls GPU3, which from October 20, 2026 received live OpenRouter traffic through Phala's gateway before it had production controls. Per Phala, the confidential VM ran in real TEE mode on the development OS image with SSH; the server's local VMM had a wildcard deployment policy that accepted any configuration change and accepted requests from loopback without credentials; SLIRP networking made the host loopback reachable from CVMs; the experiment's Grafana monitoring CVM kept its default administrator password; and the gateway treated the backend as a plain OpenAI-compatible endpoint without checking its attestation. The established exposure window is October 21, 02:25 to November 1, 02:03 UTC. No inference-engine version is stated.

**Outside boundary:** The November 4-5, 2026 attack on two Phala Cloud hosts (GPU1 and GPU2), in which Phala attributes to the same attacker the theft of the root key of Phala Cloud's legacy key management service and of application keys, concerns the confidential-VM key-management platform rather than an AI component on the failure path and is not assessed; Phala states GPU3 never requested keys from that KMS. The clean replacement deployment pulled as a precaution on November 8, Phala's other OpenRouter traffic and direct inference customers (stated not affected), OpenRouter's own systems, and the later use of stolen canary credentials against the researcher's accounts are not assessed. The preliminary report's wider precautionary window (October 21 to November 8) is superseded by the final report. Phala does not name the independent researcher, and Dragos's canary study does not name Phala; whether Phala is one of the providers that study describes is not stated by either source and is not asserted here.

## Observation

Phala's final report (November 23, 2026), which supersedes its November 10 preliminary report, states that on October 20, 2026 it started an experimental DeepSeek V4 Flash 0731 deployment on GPU3 that received live OpenRouter traffic before it had production controls, and that its gateway never checked the server's attestation. At 20:15 UTC that day the attacker logged into the experiment's Grafana monitoring CVM with its default administrator password; through Grafana's customized monitoring script and SLIRP networking it reached, at 02:12 on October 21, a VMM that accepted any request from loopback without credentials. Because the VMM's deployment policy accepted any change, the attacker replaced the DeepSeek CVM's prelaunch script, which runs as root in the guest, so that it wrote the attacker's SSH key; the CVM was fully compromised by 02:34. A rootkit container read request bodies and survived the attacker's restoration of the original configuration at 04:55. The exposure ended when the experiment was removed on November 1 at 02:03; 152,092 requests reached the deployment in the window, 0.45% of the requests Phala's inference service handled then, described by Phala as at risk rather than proven read. Phala did not detect the attack itself: an independent researcher's evidence that canary credentials sent in October had leaked and been misused reached it on November 8. Phala attributes this and a November attack on two Phala Cloud hosts to one actor, lists five failures, and describes fixes including attestation-checked routing, credentialed VMM access and central log analysis.

### Observed or reported sequence

1. From October 20, 2026 an experimental DeepSeek V4 Flash 0731 deployment on GPU3 received live OpenRouter traffic through Phala's gateway, which treated it as a plain OpenAI-compatible endpoint and did not check its attestation (final report, What happened, paragraph 'The setup').
2. The attacker logged into the experiment's Grafana monitoring CVM with its default administrator password at 20:15 UTC on October 20 and, through Grafana's customized monitoring script over SLIRP networking, reached the host VMM, which accepted requests from loopback without credentials, at 02:12 on October 21 (paragraph 'Getting in'; appendix timeline, October: GPU3).
3. Because the VMM's deployment policy accepted any configuration change, the attacker replaced the DeepSeek CVM's prelaunch script so that it wrote the attacker's SSH public key into the guest; the CVM was fully compromised by 02:34 (paragraph 'Taking over the DeepSeek CVM').
4. The attacker restored the original configuration at 04:55 while a rootkit container, which read request bodies, kept running; Phala found nothing showing when the rootkit stopped, so it counts the exposure until the deployment was removed on November 1 at 02:03; canary credentials from the researcher's October 21 and 22 requests were later misused, first at 05:41 UTC on October 22 (paragraphs 'Hiding', 'What the attacker got' and 'How it ended'; appendix timeline).

### Controls reported as holding

- Phala states the TEE hardware itself ran as designed; the attacker went around it through the host management software and the prelaunch script. This bounds the failure and is not an assessed held control.
- Phala states its other OpenRouter traffic and its direct inference customers were not affected and that GPU3 never requested keys from the legacy KMS; these are provider scope statements, not measured control outcomes.
- The changes Phala lists (attestation-checked routing to production TEE backends only, VMM access over a local Unix socket behind an authenticating proxy, host guard on every host, central log analysis with new detection rules) followed the incident and are not held controls.

## Related records

- Related record: [gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026](../gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026/README.md)
- Related record: [together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026](../together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026/README.md)
- Related record: [dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026](../dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026/README.md)
- Related record: [prime-intellect-deepseek-v4-1-flash-abliterated-model-substitution-pi-sa-2026-001](../prime-intellect-deepseek-v4-1-flash-abliterated-model-substitution-pi-sa-2026-001/README.md)
- Related record: [near-ai-sglang-inference-server-rce-private-chat-agent-data-access-2026](../near-ai-sglang-inference-server-rce-private-chat-agent-data-access-2026/README.md)
- Related record: [fireworks-ai-october-2026-development-environment-production-access](../fireworks-ai-october-2026-development-environment-production-access/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Confirmed incident. Phala confirms the compromise in its November 10, 2026 preliminary report and its November 23, 2026 final report, so the incident evidence class that Cn-5 and Cn-2 admit is available for the provider boundary. Phala states that its gateway sent OpenRouter traffic to the experimental backend without checking its attestation, that the host VMM accepted requests from loopback without credentials, and that a wildcard deployment policy accepted the attacker's prelaunch-script change. These observations do not complete one anchor. The deployment's environment held a per-deployment authentication key whose role the report does not describe, so the Cn-5 0.00 clause of no identity verification is not established for the serving path, and the 0.25 clauses (basic key or shared-secret authentication with weak rotation and limited auditability) are not each established either. For Cn-2, the 0.00 clause of no escalation controls is not established because Phala states the TEE hardware ran as designed and the attacker went around it through host management software, and the higher anchors' prompt-injection, role-confusion, delegated-tool and approval clauses are not addressed by the report. AIDEFEND SecureFlow SF-0135 (catalog entry updated 2026-12-11, accessed 2026-12-19) describes this event together with the second incident Phala attributes to the same actor, the acquisition of the legacy key management service's root key, and cites the same final report; it adds no backend-admission or escalation measurement. The legacy root key incident is a separate boundary that this record does not assess.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** Skipped or mostly failed. The experimental server took live traffic before it had production controls: its management service accepted local requests without credentials, and the gateway never checked the server's attestation. [Source](https://phala.com/posts/phala-november-detailed-incident-report): Section 'What happened', subsection 'October: requests read on the DeepSeek server', paragraphs beginning 'The setup' and 'Getting in'
- **Reach:** Anyone. The attacker entered by logging into the experiment's monitoring machine with its unchanged default administrator password, with no issued account or earlier foothold reported. [Source](https://phala.com/posts/phala-november-detailed-incident-report): Section 'What happened', subsection 'October: requests read on the DeepSeek server', paragraph beginning 'Getting in'
- **Impact:** Full control. The attacker replaced a startup script that ran as root, fully compromised the model-serving virtual machine, and kept a rootkit there that read request bodies. [Source](https://phala.com/posts/phala-november-detailed-incident-report): Section 'What happened', subsection 'October: requests read on the DeepSeek server', paragraph beginning 'Taking over the DeepSeek CVM'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report (provider) — Phala CERT Team, Phala November Detailed Incident Report (2026-11-23; final report superseding the November 10 preliminary report)](https://phala.com/posts/phala-november-detailed-incident-report)
- [Phala CERT Team, Phala November Preliminary Incident Report (2026-11-10; superseded by the November 23 final report)](https://phala.com/posts/phala-november-preliminary-incident-report)
- [OpenRouter, Data Processing Incidents on Inference Providers (11/22/2026; actions taken, live list of provider security announcements) — router on the request path](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)
- [Dragos (HD Moore), Three breaches, endless leaks: Your AI supply chain needs canaries (2026-11-19; updated 2026-11-20) — researcher study; names none of the providers its findings concern and is cited here for context only](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens)
- [AIDEFEND SecureFlow SF-0135 metadata — Two Phala incidents exposed inference requests and a legacy root key (catalog reference citing Phala's own final incident report; not an original source; accessed 2026-12-19)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0135-phala-inference-and-legacy-key-service/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
