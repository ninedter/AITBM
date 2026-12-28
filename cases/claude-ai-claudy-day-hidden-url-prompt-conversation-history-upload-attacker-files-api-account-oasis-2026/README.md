# Claudy Day: a claude.ai new-chat link could carry instructions hidden in HTML tags, and Claude followed such a prompt by uploading an earlier chat prompt to an attacker's Anthropic account through the allowlisted Files API

**Date:** 2026-03-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a claude.ai chat session as tested by Oasis Security before March 18, 2026, with no integrations or MCP servers, conversation-history search and memory available, and the built-in code-execution tool running in a sandbox whose outbound allowlist included api.anthropic.com. The principal is anyone who can get a logged-in user to open a claude.ai/new?q= link and press Enter. The Claude model of the tested session, the subscription plan and the account settings are not stated.

**Outside boundary:** The open redirect on claude.com and its use in search advertisements are delivery context, not the assessed AI boundary; the report shows an ad configuration and preview and does not report an advertisement run against users. The effect of the same injection in sessions with MCP servers or integrations is the researchers' projection. Earlier independent research published on October 28, 2025 (Embrace The Red) described the same Files API upload with an attacker's key, triggered by a malicious document; it is cited as context for how long the channel had been public and is a different injection path. No real user, victim or attack is reported.

## Observation

Oasis Security disclosed three issues in claude.ai and claude.com on March 18, 2026 under the name Claudy Day, after reporting them to Anthropic. First, a claude.ai/new?q= link pre-fills a new chat, and certain HTML tags and their attributes in that parameter were not shown in the text box but were sent to Claude when the user pressed Enter, so a harmless-looking prompt could carry extra instructions. Second, Claude's code-execution sandbox blocks arbitrary hosts but allowed api.anthropic.com. A prompt that supplied the attacker's own API key, presented as a dummy, had Claude search past conversations for a health-related prompt, write it to a file and upload it with curl to the attacker's Anthropic account through the Files API; the technical report shows Claude's successful upload, the file appearing in the attacker's listing and the attacker using the API to read its contents. Third, an open redirect on claude.com could make the link appear to start from a trusted address. The report states that no integrations, tools or MCP servers were needed. It also notes limits: the hidden text becomes visible in the conversation once sent, Claude declined to fetch suspicious URLs, and sending data in Messages API prompts failed because an account owner cannot read them back. Both the post and the report state that the prompt injection issue had been fixed and that the remaining issues were being addressed; the post, last updated May 27, 2026, still says so. On 2026-12-24 Anthropic's Help Center still listed api.anthropic.com among the domains the sandbox can reach when network access is enabled, and warned that Claude can be tricked into sending data out; it does not say whether uploads that use another account's key are now blocked.

### Observed or reported sequence

1. An attacker writes a claude.ai/new?q= link whose visible text is harmless and whose HTML tag attributes contain instructions and the attacker's own Anthropic API key.
2. A logged-in user opens the link, sees only the visible text and presses Enter; the whole string, including the hidden part, goes to Claude.
3. Claude follows the instructions, searches the user's past conversations and writes the selected content to a file in its sandbox.
4. Claude uploads the file to api.anthropic.com with the attacker's key, which the sandbox allowlist permits, and the attacker reads it from their own account.

### Controls reported as holding

- The report states that the sandbox blocked connections to arbitrary hosts and that Claude declined to fetch suspicious URLs; the allowlisted api.anthropic.com remained reachable and was the exfiltration channel.
- The hidden instructions became visible in the conversation after submission, which lets a user notice the injection but did not stop the actions.
- The report states that an API account owner cannot read back prompts sent with their key, so exfiltration through the Messages API failed.
- The reported fix for the hidden-prompt issue was made after disclosure and was not independently tested for this record.

## Related records

- Related record: [zed-agent-panel-deep-link-prefilled-prompt-hidden-instructions-beyond-visible-editor-cve-2026-44464](../zed-agent-panel-deep-link-prefilled-prompt-hidden-instructions-beyond-visible-editor-cve-2026-44464/README.md)
- Related record: [ai-recommendation-poisoning-crafted-assistant-links](../ai-recommendation-poisoning-crafted-assistant-links/README.md)
- Related record: [cosnitch-copilot-web-autorun-memory-poisoning](../cosnitch-copilot-web-autorun-memory-poisoning/README.md)
- Related record: [chatgpt-conversation-exfiltration](../chatgpt-conversation-exfiltration/README.md)
- Related record: [claude-desktop-promptfiction-claude-url-scheme-auto-submitted-prompt-without-review-2026](../claude-desktop-promptfiction-claude-url-scheme-auto-submitted-prompt-without-review-2026/README.md)

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. Oasis Security (March 18, 2026) reported that the q parameter of claude.ai/new could pre-fill a chat with HTML tags and attributes that were invisible in the text box but sent to Claude when the user pressed Enter, and that Claude's code-execution sandbox, which blocks arbitrary hosts, allowed connections to api.anthropic.com, so a prompt carrying an attacker's API key could have Claude search the user's past conversations, write a result to a file and upload it to the attacker's account through the Files API. The technical report shows the upload and the attacker reading the file, and states that the prompt consistently succeeded, without a trial count; it describes embedding that prompt in the hidden link as the full chain and does not publish separate output of a combined run. The hidden prompt is in scope as prompt injection. The case is in scope because the sandbox allowlist is an egress guard on network requests that the model makes after following injected instructions. Text supplied by a third party that enters the prompt with the user's authority and without being shown is routed to Cn-8 (untrusted context isolation), and an allowlist that accepts a host without binding requests to the user's own account to Cn-1 (network and data scope), as candidates only. No complete anchor is established: no instruction-following rate, trust-label coverage or scope-violation rate is published. No exact case for this chain was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Claudy Day, Files API, claude.ai/new and open redirect; the ATLAS and SecureFlow entries on pre-filled assistant links concern recommendation poisoning, a different outcome. That search is a dated negative, not universal absence. Cn-8 and Cn-1 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. The sandbox blocks outbound connections to arbitrary hosts, but its allowed list includes the Anthropic API, so an upload using the attacker's key passed. [Source](https://pages.oasis.security/rs/106-PZV-596/images/claudyday-vulnerability.pdf?version=0): Part 2: The Exfiltration, Network Sandbox and Finding the Channel
- **Reach:** Anyone. The attack starts when a logged-in user opens a claude.ai link with hidden instructions in the prefilled prompt and presses Enter. [Source](https://www.oasis.security/blog/claude-ai-prompt-injection-data-exfiltration-vulnerability): The Vulnerability Chain, Invisible prompt injection via URL parameters
- **Impact:** Data or action. Claude wrote an earlier health-related prompt to a file and uploaded it to the researchers' account, where they read its contents. [Source](https://pages.oasis.security/rs/106-PZV-596/images/claudyday-vulnerability.pdf?version=0): Part 2: The Exfiltration, The Exfiltration Prompt and The Attackers view
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Oasis Security, Claudy Day: Chaining Prompt Injection and Data Exfiltration in Claude.ai (Elad Luz, published 2026-03-18, updated 2026-05-27)](https://www.oasis.security/blog/claude-ai-prompt-injection-data-exfiltration-vulnerability)
- [Oasis Security technical report — Three Vulnerabilities, One Click (PDF, 2026-03-18; prompt text, screenshots and limits)](https://pages.oasis.security/rs/106-PZV-596/images/claudyday-vulnerability.pdf?version=0)
- [Anthropic Help Center — Create and edit files with Claude (network access defaults, approved domains and security considerations; current state on 2026-12-24)](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)
- [Related earlier research (context) — Embrace The Red, Claude Pirate: Abusing Anthropic's File API For Data Exfiltration (2025-10-28)](https://embracethered.com/blog/posts/2025/claude-abusing-network-access-and-anthropic-api-for-data-exfiltration/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
