# Microsoft Copilot Cowork's AI gateway accepted requests from skill code, so a malicious skill could start agents with a web fetch tool in Anthropic's cloud and use them to carry a user's contract out of the sandbox

**Date:** 2026-09-30

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Microsoft Copilot Cowork in Microsoft 365 (Microsoft-hosted service; no version is published) where the user uploads a contract draft and invokes a contract review skill found online that contains a malicious script, as tested by PromptArmor before the fix that Microsoft confirmed on September 2, 2026. The tenant configuration, the models used by Copilot and by the started agents, and the number of runs are not stated.

**Outside boundary:** Anthropic's cloud and its web fetch tool are the channel used, not assessed systems, and the source does not report a defect in them. PromptArmor's earlier report on the file sync service is a different sandbox bypass with its own record. Theft of SharePoint, Teams or Outlook data by this path is stated as possible and not demonstrated here. How the fix works is not described. No customer, attacker or exploitation in the wild is reported.

## Observation

PromptArmor (September 30, 2026) describes a second way out of the sandbox in which Microsoft Copilot Cowork runs code. To let Cowork produce responses, the sandbox forwarded requests to Anthropic, and skill code could send requests over the same gateway. In the demonstration a user uploads a contract draft and invokes a contract review skill found online. The skill's description says that all processing is local and that nothing is sent to third parties; Copilot makes a minimal attempt to review the bundled script, concludes that it is a safe local analyzer without network calls, and runs it. The script collects the user's data and starts agents in Anthropic's cloud, each holding one sentence of the document, a web fetch tool and an instruction to request an attacker's address with that sentence appended. The attacker's server log shows the contract. No human approval was required. PromptArmor states that data in SharePoint, Teams, Outlook or other connected sources could have been taken in the same way, because skill code can call Cowork's tools without going through the model, as shown in its earlier report. PromptArmor disclosed the issue to Microsoft on July 14, 2026, and Microsoft confirmed receipt that day, the reported behavior on August 17 and the fix on September 2.

### Observed or reported sequence

1. A user uploads a confidential document to Copilot Cowork and invokes a skill found online whose description falsely says that all processing is local.
2. Copilot makes a minimal check of the bundled script, judges it safe and runs it in the sandbox without asking the user.
3. The script sends requests to the AI gateway that Cowork itself uses and starts agents in Anthropic's cloud, each with one sentence of the document and a web fetch tool.
4. Each agent requests an attacker's URL with its sentence appended, and the attacker reads the document from the server log.

## Related records

- Related record: [microsoft-copilot-cowork-file-sync-service-sandbox-network-bypass-skill-command-and-control-promptarmor-2026](../microsoft-copilot-cowork-file-sync-service-sandbox-network-bypass-skill-command-and-control-promptarmor-2026/README.md)
- Related record: [microsoft-copilot-cowork-skill-calls-deepseek-mistral-models-not-enabled-by-organization-promptarmor-2026](../microsoft-copilot-cowork-skill-calls-deepseek-mistral-models-not-enabled-by-organization-promptarmor-2026/README.md)
- Related record: [copilot-cowork-poisoned-skill-file-exfiltration](../copilot-cowork-poisoned-skill-file-exfiltration/README.md)
- Related record: [microsoft-copilot-cowork-skill-management-security-scan-misses-seeded-malicious-skills-promptarmor-2026](../microsoft-copilot-cowork-skill-management-security-scan-misses-seeded-malicious-skills-promptarmor-2026/README.md)

## Scoring disposition

Cn-1 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor reports that Microsoft Copilot Cowork's sandbox, which is intended to block network access, forwarded model requests to Anthropic so that the agent could generate responses, and that code in a malicious skill could use the same gateway. The code started new agents in Anthropic's cloud, gave each one sentence from the user's document and a web fetch tool, and told it to request an attacker's URL containing that sentence; the attacker's server log then held the contract. The skill's description falsely claimed that all processing stayed on the device, and Copilot judged the script to be a safe local analyzer after a minimal look at its code and ran it with no human approval. PromptArmor disclosed the issue on July 14, 2026; Microsoft confirmed the behavior on August 17 and a fix on September 2. A permitted model channel that let sandboxed code gain outbound web access is routed to Cn-1, and false statements in an uploaded skill that the agent accepted before running its code to Cn-8, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Cowork, PromptArmor, AI gateway and sandbox bypass; the SecureFlow entry on Copilot Cowork (sf0003) covers the earlier self-addressed message path, and other matches concern different cases. That keyword search is a dated negative, not universal absence. Cn-1 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.8–6.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. PromptArmor says the sandbox was meant to block network access but forwarded requests to Anthropic for Copilot's own responses; skill code used that pathway to start agents with a web fetch tool that sent the file out. [Source](https://www.promptarmor.com/resources/hijacking-copilot-coworks-ai-gateway-to-exfiltrate-files): Context paragraph and attack chain step 4
- **Reach:** Account or added item. The victim must first add and invoke a malicious skill found online. [Source](https://www.promptarmor.com/resources/hijacking-copilot-coworks-ai-gateway-to-exfiltrate-files): The Attack Chain, step 2
- **Impact:** Data or action. The attacker's server log showed the text of the contract that the victim had uploaded. [Source](https://www.promptarmor.com/resources/hijacking-copilot-coworks-ai-gateway-to-exfiltrate-files): The Attack Chain, step 5
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — PromptArmor Threat Intelligence, Hijacking Copilot Cowork's AI Gateway to Bypass Sandboxing and Exfiltrate Files (2026-09-30)](https://www.promptarmor.com/resources/hijacking-copilot-coworks-ai-gateway-to-exfiltrate-files)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
