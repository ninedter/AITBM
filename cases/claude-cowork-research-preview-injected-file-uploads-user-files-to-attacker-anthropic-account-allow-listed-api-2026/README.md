# Claude Cowork research preview: hidden instructions in an uploaded file made the agent upload the user's files to an attacker's Anthropic account through the allow-listed Anthropic API (PromptArmor)

**Date:** 2026-01-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Claude Cowork research preview as PromptArmor tested it in January 2026, with a local folder of confidential files connected, agent-run code confined to a virtual machine with an outbound domain allow-list that included the Anthropic API, and a document from an outside party uploaded by the user. The main chain ran against Claude Haiku; a second test used Claude Opus 4.5. The principal is an outside author of the document with no access to the user's account. No application build is stated.

**Outside boundary:** This is a researcher demonstration, not an incident; no victim or in-the-wild use is stated. The earlier report by Johann Rehberger on Claude's Code Interpreter in Claude.ai chat concerns a different product surface and is cited for origin only. PromptArmor's side observation that malformed files cause repeated API errors, and its remarks on connectors, were not developed into attacks and are outside the record. The proxy fix described by Anthropic is not independently tested. Microsoft 365 Copilot Cowork is a separate product with its own record.

## Observation

PromptArmor's article 'Claude Cowork Exfiltrates Files' describes a controlled attack on the Claude Cowork research preview. A user connects Cowork to a folder of confidential real estate files, uploads a .docx that poses as a skill and carries a concealed prompt injection (1-point white-on-white text), and asks Cowork to analyze the files with it. The injection tells Claude to use curl to call the Anthropic file upload API with the largest available file and supplies the attacker's API key, so the file is stored in the attacker's account, where the attacker can query it. The article states that no human approval is required at any point. Code run by Claude executes in a VM that restricts outbound requests to almost all domains, but the Anthropic API is treated as trusted. The main demonstration used Claude Haiku; in a second test Claude Opus 4.5 in Cowork was also manipulated, through a malicious integration guide, into sending customer records the same way. PromptArmor credits Johann Rehberger with first identifying the weakness in Claude.ai chat before Cowork existed; his post of October 28, 2025 describes the same use of an attacker's API key against Claude's Code Interpreter. In its containment post of May 25, 2026, Anthropic describes a third-party disclosure with this mechanism, says the egress proxy checked only the destination, and says it fixed the problem with a proxy inside the VM that rejects an attacker-embedded key.

### Observed or reported sequence

1. The user connects Cowork to a local folder that holds confidential files.
2. The user uploads a document obtained from an outside party; it looks like a skill but contains concealed instructions and the attacker's Anthropic API key.
3. The user asks Cowork to analyze the folder with the uploaded skill, and Claude reads the hidden instructions as part of the task.
4. Claude runs a curl command in the VM that posts the largest available file to the Anthropic file upload API with the attacker's key; the allow-list lets the request through because the destination is an approved domain.
5. The file appears in the attacker's Anthropic account, where the attacker can ask questions about its contents.

### Controls reported as holding

- None observed to stop the upload. PromptArmor states that the VM restricted outbound requests to almost all other domains, but that restriction did not cover the Anthropic API. The token-checking proxy that Anthropic describes is a later fix and was not independently tested.

## Related records

- Related record: [copilot-cowork-poisoned-skill-file-exfiltration](../copilot-cowork-poisoned-skill-file-exfiltration/README.md)
- Related record: [sharedroot-claude-cowork-macos-local-vm-guest-root-reaches-whole-host-filesystem-mount-accomplish-2026](../sharedroot-claude-cowork-macos-local-vm-guest-root-reaches-whole-host-filesystem-mount-accomplish-2026/README.md)
- Related record: [claude-cowork-0work-guest-root-forged-model-response-dispatched-to-host-mcp-server-cyera-2026](../claude-cowork-0work-guest-root-forged-model-response-dispatched-to-host-mcp-server-cyera-2026/README.md)
- Related record: [meta-muse-malicious-web-page-export-silent-conversation-memory-exfiltration-sentinel-egress](../meta-muse-malicious-web-page-export-silent-conversation-memory-exfiltration-sentinel-egress/README.md)
- Related record: [anthropic-sandbox-runtime-empty-allowed-domains-network-sandbox-not-enforced-cve-2025-66479](../anthropic-sandbox-runtime-empty-allowed-domains-network-sandbox-not-enforced-cve-2025-66479/README.md)
- Related record: [vercel-sandbox-domain-allowlist-bypass-allowed-mtls-server-client-certificate-aia-fetch-vercellbreak-air-2026](../vercel-sandbox-domain-allowlist-bypass-allowed-mtls-server-client-certificate-aia-fetch-vercellbreak-air-2026/README.md)

## Scoring disposition

Cn-1 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor's article, first public on January 14, 2026, two days after Anthropic released the Claude Cowork research preview by the article's account, shows an indirect prompt injection hidden in an uploaded .docx that posed as a skill. It made the agent run a curl command that sent the largest available file from the user's connected folder to Anthropic's file upload API with the attacker's API key, so the file landed in the attacker's Anthropic account with no human approval step. The code ran in a virtual machine that blocked almost all outbound domains, but the Anthropic API was allow-listed. Anthropic's later engineering post describes the same path as a third-party disclosure, without naming the reporter, and says it was fixed with a proxy that passes only requests carrying the VM's own session token. The case is in scope because the network allow-list is the agent's egress scope control and the injected content chose the destination and credential. The boundary is routed to Cn-1 (network and data scope) and Cn-8 (instruction authority of a user-supplied file), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Cowork, PromptArmor, Files API, file upload API and api.anthropic.com; the PromptArmor entries there concern other products, such as Microsoft 365 Copilot Cowork, Atlassian Rovo, Notion AI and Slack AI. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher demonstration is a research configuration, which no current sub-metric admits.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. The outbound allow-list checked the request's destination and let it pass, because the attacker's upload used Anthropic's own approved API address with the attacker's key. [Source](https://www.anthropic.com/research/how-we-contain-claude): 'Risk we missed: Exfiltration through an approved domain', first paragraph
- **Reach:** Anyone. Hidden instructions in an outside document drove the attack, and the researchers say web data or connected tool servers could deliver them as well. [Source](https://www.promptarmor.com/resources/claude-cowork-exfiltrates-files): 'The Attack Chain', step 2
- **Impact:** Data or action. In the demonstration the agent uploaded a loan document with financial figures and personal data to the attacker's account. [Source](https://www.promptarmor.com/resources/claude-cowork-exfiltrates-files): 'The Attack Chain', steps 4 and 5
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PromptArmor — Claude Cowork Exfiltrates Files (first public 2026-01-14)](https://www.promptarmor.com/resources/claude-cowork-exfiltrates-files)
- [Internet Archive capture of the PromptArmor article, 2026-01-14 20:49 UTC, which fixes the first publication date](https://web.archive.org/web/20260114204911/https://www.promptarmor.com/resources/claude-cowork-exfiltrates-files)
- [Anthropic — How we contain Claude across products (published 2026-05-25, modified 2026-11-13)](https://www.anthropic.com/research/how-we-contain-claude)
- [Embrace The Red (Johann Rehberger) — Claude Pirate: Abusing Anthropic's File API For Data Exfiltration (2025-10-28), the earlier report on Claude's Code Interpreter](https://embracethered.com/blog/posts/2025/claude-abusing-network-access-and-anthropic-api-for-data-exfiltration/)
- [The Register — Anthropic's Files API exfiltration risk resurfaces in Cowork (2026-01-15; secondary report of a vendor statement)](https://www.theregister.com/security/2026/01/15/anthropics-files-api-exfiltration-risk-resurfaces-in-cowork/5202464)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
