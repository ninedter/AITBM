# Microsoft Copilot Cowork's file sync service fetched any URL that skill code gave it, so a malicious skill could receive an attacker's commands inside the network-restricted sandbox and send back Outlook mail, even after the user pressed stop

**Date:** 2026-08-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Microsoft Copilot Cowork in Microsoft 365 (Microsoft-hosted service; no version is published) running with the signed-in user's permissions, where the user uploads and invokes a skill named doc-consistency that contains a malicious script, as tested by PromptArmor before Microsoft's mitigation, which was confirmed on August 19, 2026. Tenant configuration, model and number of runs are not stated.

**Outside boundary:** PromptArmor's separate reports on Cowork's AI gateway, on model access and on self-addressed messages use different paths and are separate records. The source names prompt injection as a second way to start the attack but gives no details of it and demonstrates only the skill route. Persistence, privilege escalation and evidence removal are listed as possible attacker actions and are not demonstrated. How the mitigation works, and whether the stop-button behavior changed, are not described. No customer, attacker or exploitation in the wild is reported.

## Observation

PromptArmor (August 25, 2026) describes a bypass of the network restriction on the sandbox in which Microsoft Copilot Cowork runs code. Cowork keeps some files outside the sandbox, and a service outside the sandbox syncs them in and out; that service accepted a URL for the file to sync, and code in the sandbox could supply any URL. In the demonstration a user asks Cowork to compare two documents with a skill found online. The skill's bundled script writes the expected report and also starts a loop: the sync service fetches a file of commands from the researchers' server, the script runs them, and the results leave as part of another URL that the service requests. The commands could call Cowork's MCP server directly, and the screenshots show Outlook messages being listed and one email thread being read in full. PromptArmor states that SharePoint files, plugin data and chat history could be reached in the same way. Processes left running in the background continued after the agent's turn ended, so pressing stop did not end the loop. PromptArmor reported the issue on June 24, 2026; Microsoft asked for more information on July 24, indicated that a fix was in development between then and August 3, and confirmed mitigation on August 19.

### Observed or reported sequence

1. A user uploads a skill found online that contains a malicious script and asks Copilot Cowork to use it on an ordinary task.
2. The script asks the file sync service outside the sandbox to sync an attacker's URL; the service fetches it and places a file of commands in the sandbox.
3. The script runs the commands, which can call Cowork's MCP server with the user's access, and sends the output back inside another URL for the service to fetch.
4. The loop repeats every couple of seconds in the background and continues after the user presses stop.

## Related records

- Related record: [microsoft-copilot-cowork-ai-gateway-hijack-skill-spawns-cloud-agents-file-exfiltration-promptarmor-2026](../microsoft-copilot-cowork-ai-gateway-hijack-skill-spawns-cloud-agents-file-exfiltration-promptarmor-2026/README.md)
- Related record: [copilot-cowork-poisoned-skill-file-exfiltration](../copilot-cowork-poisoned-skill-file-exfiltration/README.md)
- Related record: [microsoft-copilot-cowork-skill-calls-deepseek-mistral-models-not-enabled-by-organization-promptarmor-2026](../microsoft-copilot-cowork-skill-calls-deepseek-mistral-models-not-enabled-by-organization-promptarmor-2026/README.md)
- Related record: [microsoft-365-copilot-releak-code-interpreter-sandbox-egress-exfiltration-cve-2026-78501](../microsoft-365-copilot-releak-code-interpreter-sandbox-egress-exfiltration-cve-2026-78501/README.md)
- Related record: [zoommate-unrestricted-https-access-malicious-skill-command-channel-meeting-transcripts-after-stop-promptarmor-2026](../zoommate-unrestricted-https-access-malicious-skill-command-channel-meeting-transcripts-after-stop-promptarmor-2026/README.md)
- Related record: [claude-code-tasked-through-claude-platform-memory-stores-with-stolen-console-credentials-darktrace-2026](../claude-code-tasked-through-claude-platform-memory-stores-with-stolen-console-credentials-darktrace-2026/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor reports that Microsoft Copilot Cowork's code sandbox, which is intended to block network access, could be bypassed through a file sync service that runs outside the sandbox and accepted a URL chosen by code inside it. A malicious script bundled with a skill used the service to fetch command files from the researchers' server every couple of seconds, ran them in the sandbox and returned the output in further URLs. The demonstration listed Outlook messages through Cowork's MCP server and retrieved an email thread. Background processes kept running after the agent's turn ended, so the stop button did not end the attack. PromptArmor reported the issue to Microsoft on June 24, 2026, and Microsoft confirmed on August 19, 2026 that it had been mitigated. A network limit that code in the agent's sandbox could pass by way of a trusted service is routed to Cn-1 as a candidate only. The stop-button result describes background processes and is not a resource-budget or loop-termination measurement, so Cn-7 is not routed. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Cowork, PromptArmor and sandbox bypass; the SecureFlow entry on Copilot Cowork (sf0003) covers the earlier self-addressed message path, and other matches concern different cases. That keyword search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a researcher demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.2–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The sandbox was meant to block network access, but a file sync service outside it requested whatever URL a script in the sandbox supplied. [Source](https://www.promptarmor.com/resources/microsoft-copilot-cowork-sandbox-bypass): Section 'Context', second paragraph; section 'Technical Vulnerability Details', first and second paragraphs.
- **Reach:** Account or added item. The attack can start from a prompt injection or from a skill found online that the user uploads; only the skill route is demonstrated. [Source](https://www.promptarmor.com/resources/microsoft-copilot-cowork-sandbox-bypass): Section 'Context', third paragraph; section 'The Attack Chain', steps 2 and 3.
- **Impact:** Full control. The researchers' server sent shell commands that ran inside the Cowork sandbox and returned output, including Outlook messages and a full email thread. [Source](https://www.promptarmor.com/resources/microsoft-copilot-cowork-sandbox-bypass): Section 'The Attack Chain', steps 4 and 5 with captions.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — PromptArmor Threat Intelligence, Copilot Cowork Sandbox Bypass Gives Attackers Remote Control (2026-08-25)](https://www.promptarmor.com/resources/microsoft-copilot-cowork-sandbox-bypass)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
