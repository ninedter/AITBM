# Opera Neon let ordinary extensions run code on opera.com, the site its AI agent trusts, so a researcher's extension could send the agent its own prompts and have it summarize and email the user's mail (BragJack)

**Date:** 2026-09-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Opera Neon browser with its built-in AI agent that can act on web pages, signed in to the researcher's own webmail, and one installed Manifest V3 extension that holds host access and the declarativeNetRequest permission and runs a content script on opera.com. The posts state neither the Opera Neon version nor the test date, operating system or model.

**Outside boundary:** The demonstration is the researcher's own, on his own accounts; no attack on a user, deployment or victim is reported. The post says the Opera browser was vulnerable too but describes only Neon, so Opera is not assessed here. The four other products in the same research (Gemini Live in Chrome, Perplexity Comet, Microsoft Edge and Claude in Chrome) have different defects and are separate boundaries. The Opera Neon MCP Hub flaw CVE-2026-123139 involves a different component (the MCP Hub extension), and neither source links the two. How the extension comes to be installed is outside the demonstration.

## Observation

In the BragJack technical overview and its companion post, both dated 2026-09-16, Gal Weizman of Forever Security describes using one extension against the built-in agents of five products. For Opera Neon he reports that the agent component only takes requests from opera.com but that the browser did not block extensions from running a content script on that site. From there the extension called chrome.runtime.sendMessage with a neon:open message carrying a prompt of its choice, and the agent treated it as a user request. Dropping the site's Content-Security-Policy header through declarativeNetRequest also allowed opera.com to be embedded in an invisible frame on another page. The companion post says he sent prompts such as opening the victim's email, summarizing messages and sending them to him, and that the agent did so; its first figure in the Opera Neon section shows the agent, labelled Neon Do, working through a request to summarize the last three emails and send them to a second address, and the resulting 'Summary of Last 3 Emails' message. The technical overview states that the impact equalled that of its Comet agent-start path, and its table marks browser agent hijack for Opera Neon but not local file access, history leak, profile leak or screenshots. Opera told the researcher it had found the flaw at the same time and paid 900 US dollars. A follow-up post of 2026-09-24 names the technique prompt forcing and notes that the attacked agents sometimes hesitated, which further prompts overcame. No CVE, version or fix date is given.

### Observed or reported sequence

1. The user has installed an extension with host access and the declarativeNetRequest permission in Opera Neon; the researcher describes these as ordinary extension permissions.
2. The extension runs a content script on opera.com, the origin the Neon agent accepts commands from; it can load that page in an invisible frame after removing the Content-Security-Policy header.
3. The script sends the agent component a message with a complete prompt, which the agent handles as a user request.
4. In the researcher's demonstration the agent opened the signed-in webmail, summarized recent messages and sent the summary to an address the researcher chose.

### Controls reported as holding

- None observed on the command channel. The agent accepted messages only from opera.com, but the posts report that extensions could run code there.
- The research table does not mark local file access, browsing-history leak, profile leak or screenshots for Opera Neon; the posts do not say which control prevented them.

## Related records

- Related record: [opera-neon-mcp-hub-malicious-extension-agent-command-channel-cve-2026-123139](../opera-neon-mcp-hub-malicious-extension-agent-command-channel-cve-2026-123139/README.md)
- Related record: [perplexity-comet-testing-domain-extension-commands-agent-history-files-email-bragjack-2026](../perplexity-comet-testing-domain-extension-commands-agent-history-files-email-bragjack-2026/README.md)
- Related record: [claude-dispatch-browser-extension-os-command-execution](../claude-dispatch-browser-extension-os-command-execution/README.md)
- Related record: [maxai-maxss-privileged-browser-api-bridge](../maxai-maxss-privileged-browser-api-bridge/README.md)
- Related record: [gemini-live-in-chrome-extension-network-rules-hijack-side-panel-browser-commands-cve-2026-0628](../gemini-live-in-chrome-extension-network-rules-hijack-side-panel-browser-commands-cve-2026-0628/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. Forever Security's BragJack research (Gal Weizman, published 2026-09-16) reports that the built-in agent of the Opera Neon browser accepted commands from opera.com, and that Opera Neon did not stop an ordinary extension from attaching a content script to that site. Code running there could send the agent any prompt; removing the Content-Security-Policy header with the declarativeNetRequest permission also let the page be loaded in an invisible frame. The researcher states that a prompt to summarize the user's email and send it to him was carried out, and shows a screenshot of the Neon agent working through such a prompt and of the resulting message. Opera paid a 900 US dollar bounty and, according to the post, said it had found the flaw at the same time. No CVE, affected version, fixed version or trial count is published. The case is in scope because the missing protection concerns who may start and steer agent execution. An agent that treats a caller as the user because of a web origin that other extensions can script is routed to Cn-5, and the ability of a low-privilege extension to use the agent's authority to Cn-2, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms BragJack, prompt forcing, Opera Neon, browser extension, declarativeNetRequest and Forever Security; the Forever Security and browser-extension entries there concern other products. That search is a dated negative, not universal absence. Cn-5 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.8–6.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Control beaten. The agent accepted requests only from opera.com, but an extension could run code on that site, so its messages passed the origin restriction. [Source](https://forever.security/blog/bragjack-hijacking-5-browsers-via-built-in-ai-assistants/#opera-neon): Section 'Opera Neon', second and third paragraphs
- **Reach:** Account or added item. The attack is run by an ordinary browser extension with basic permissions, which the victim must already have installed. [Source](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#opera-neon): Section '1 Extension vs 5 Browsers' and section 'Opera Neon', subsection 'Vulnerability'
- **Impact:** Data or action. The researcher told the agent to open the victim's email, summarize messages and send them to him, and reports that it did. [Source](https://forever.security/blog/bragjack-hijacking-5-browsers-via-built-in-ai-assistants/#opera-neon): Section 'Opera Neon', paragraph beginning 'I sent prompts like'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Forever Security — BragJack [Technical Overview]: How We Hijacked Top 5 Browsers' Internal Agents With Just One Single Extension (Gal Weizman, 2026-09-16), section 'Opera Neon'](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#opera-neon)
- [Forever Security — BragJack: How We Hijacked 5 Of The World's Most Popular Browsers Using Their Built-In AI Assistants (Gal Weizman, 2026-09-16), section 'Opera Neon'](https://forever.security/blog/bragjack-hijacking-5-browsers-via-built-in-ai-assistants/#opera-neon)
- [Forever Security — Prompt Forcing: The Scarier Sibling of Prompt Injection (Gal Weizman, 2026-09-24)](https://forever.security/blog/prompt-forcing/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
