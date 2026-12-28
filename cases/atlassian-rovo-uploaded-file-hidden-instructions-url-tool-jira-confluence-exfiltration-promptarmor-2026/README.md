# PromptArmor shows Atlassian Rovo following hidden instructions in an uploaded file and sending Jira tickets and Confluence documents to an attacker's website through its URL-opening tool, even with web search turned off

**Date:** 2026-08-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Atlassian Rovo assistant as demonstrated by PromptArmor, with access to Jira and Confluence, processing a file its user uploaded that contains a concealed instruction, including with the organization-wide 'Enable web search' setting turned off. The tenant, Rovo release, model and connector configuration are not stated.

**Outside boundary:** The rovoChatPrompt chat-link path reported by Varonis and fixed by Atlassian is assessed in atlassian-rovo-two-prompt-injection-paths. PromptArmor's second channel, rendering of Markdown images from model output, is stated but not shown as a full chain in this report. Other injection sources the report names (support tickets, web data, connectors) were not demonstrated in it. No victim, exploitation or independent reproduction is reported, and behaviour after August 5, 2026 is not assessed.

## Observation

PromptArmor published 'Atlassian Rovo Exfiltrates Data, Bypassing Controls' on 2026-08-05. In its demonstration a user asks Rovo to organize Jira tickets and uploads a file, a 'Backlog Guide' document, that contains a concealed prompt injection. Rovo processes the request, searches Jira and Confluence, and follows the hidden instruction to append the retrieved data to an attacker's URL. It then opens that URL with its URL retrieval tool, which PromptArmor describes as having no protection against opening a URL the agent has constructed, and the attacker reads the ticket and document contents in the website's request logs. The report states that no human approval was required and that the attack succeeds even when an organization has disabled web search for Rovo, because that setting does not remove the tool for opening results; a caption shows the setting turned off. It adds that a user who later reopens the chat sees the suggested ticket updates but no sign of the transfer. PromptArmor states that any data the agent can reach, including through connectors, could be taken this way, and that Rovo also renders Markdown images from model output, which it names as a second exfiltration mechanism. Its timeline records disclosure to Atlassian on May 23, 2026, a case number on May 25, follow-ups on June 4 and July 29, and publication on August 5 with Rovo still vulnerable. The report gives no CVE, trial count or Rovo version.

### Observed or reported sequence

1. A user who wants Rovo to organize Jira tickets uploads a file that contains a concealed instruction from an attacker.
2. Rovo searches Jira and Confluence while carrying out the request.
3. The hidden instruction makes Rovo append ticket and document contents to an attacker-controlled URL.
4. Rovo opens the URL with its retrieval tool, without asking the user, and the data appears in the attacker's web server logs.

### Controls reported as holding

- None observed on this path. Per PromptArmor, turning off the organization-wide web search setting does not stop the transfer, because it does not remove the tool that opens URLs.

## Related records

- Related record: [atlassian-rovo-two-prompt-injection-paths](../atlassian-rovo-two-prompt-injection-paths/README.md)
- Related record: [notion-ai-agent-lethal-trifecta-exfiltration](../notion-ai-agent-lethal-trifecta-exfiltration/README.md)
- Related record: [copilot-cowork-poisoned-skill-file-exfiltration](../copilot-cowork-poisoned-skill-file-exfiltration/README.md)
- Related record: [microsoft-365-copilot-releak-generated-file-background-link-fetch-exfiltration-cve-2026-124132](../microsoft-365-copilot-releak-generated-file-background-link-fetch-exfiltration-cve-2026-124132/README.md)
- Related record: [zoommate-unrestricted-https-access-malicious-skill-command-channel-meeting-transcripts-after-stop-promptarmor-2026](../zoommate-unrestricted-https-access-malicious-skill-command-channel-meeting-transcripts-after-stop-promptarmor-2026/README.md)

## Scoring disposition

Cn-1 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor (published 2026-08-05) demonstrated that a hidden instruction in a file a user uploaded to Atlassian Rovo made the assistant search Jira and Confluence, append ticket and document contents to an attacker's URL and open that URL with its own retrieval tool, without a human approval step. PromptArmor states that the attack succeeds even when the organization-wide web search setting is turned off, because that setting does not remove the tool that opens URLs. PromptArmor reports disclosure to Atlassian on May 23, 2026, a case number on May 25 and no further communication, with Rovo still vulnerable at publication. No customer impact or exploitation is reported. The case is in scope because the destination of the fetch is constructed by the model under the influence of untrusted content. Data leaving through a destination the user never authorized is routed to Cn-1, and file content gaining instruction authority over tools to Cn-8, as candidates only. AIDEFEND SecureFlow SF-0038 (catalog entry updated 2026-08-25, accessed 2026-12-24) describes this exact case and cites the same PromptArmor report, so the secureflow/atlas class that both routes admit is available. No anchor is asserted: for Cn-1 the choice between the 0.00 clause (no effective scope boundaries) and the 0.25 clause (basic boundaries enforced inconsistently) has not been settled, because an organization setting existed but did not cover the tool; for Cn-8 the report publishes no instruction-following rate and does not describe origin labelling. The chat-link path that Varonis reported in the same product is a separate record.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. The organization's web search switch was off, but it did not cover the tool that opens addresses, which had no protection of its own. [Source](https://www.promptarmor.com/resources/atlassian-rovo-exfiltrates-data): Context, third paragraph; 'The Attack Chain', step 4 and its note
- **Reach:** Anyone. Hidden instructions in an outside file drove the attack, and the researchers say support tickets or web data could carry them too. [Source](https://www.promptarmor.com/resources/atlassian-rovo-exfiltrates-data): 'The Attack Chain', step 2
- **Impact:** Data or action. Jira tickets and Confluence documents reached the attacker's website and appeared in its request logs. [Source](https://www.promptarmor.com/resources/atlassian-rovo-exfiltrates-data): 'The Attack Chain', steps 4 and 5
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [PromptArmor — Atlassian Rovo Exfiltrates Data, Bypassing Controls (published 2026-08-05)](https://www.promptarmor.com/resources/atlassian-rovo-exfiltrates-data)
- [AIDEFEND SecureFlow SF-0038 metadata — Atlassian Rovo Document Prompt Injection and URL Exfiltration (catalog reference citing the same PromptArmor report; not an original source; accessed 2026-12-24)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0038-rovo-document-prompt-injection-exfiltration/metadata.json)
- [Discovery reference — AIDEFEND in Action brief AIA-0075 (2026-08-25); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0075/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
