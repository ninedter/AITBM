# Perplexity Comet's built-in agent took orders from a leftover testing domain that extensions could script, so a researcher's extension read browsing history, took screenshots, opened local files and had the agent email the user's messages (BragJack)

**Date:** 2026-09-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Perplexity Comet browser with its built-in agent extension (a figure in the companion post shows extension version 1.0.79), whose externally_connectable list includes testing and staging Perplexity domains, and one installed Manifest V3 extension that holds host access and the declarativeNetRequest permission. The posts state neither the Comet browser version nor the test date, operating system or model.

**Outside boundary:** The demonstration is the researcher's own; no attack on a user, deployment or victim is reported. The four other products in the same research (Gemini Live in Chrome, Microsoft Edge, Opera Neon and Claude in Chrome) have different defects and are separate boundaries. The two existing Comet cases concern instructions hidden in calendar invites, not commands sent by an extension. The earlier disclosure that led to Comet's file-URL block is mentioned by the post but not identified there. How the extension comes to be installed is outside the demonstration.

## Observation

In the BragJack technical overview and its companion post, both dated 2026-09-16, Gal Weizman of Forever Security describes using one extension against the built-in agents of five products. For Perplexity Comet he reports that the built-in agent extension accepted messages not only from perplexity.ai, which Comet protects from debuggers, content scripts and network rules, but also from testing, staging and preview domains. testing.perplexity.com allowed content scripts but redirected to perplexity.ai before a script could run; removing the Location header through a declarativeNetRequest rule made the browser load the testing page, where a content script could send messages to the agent extension. With CALL_TOOL he obtained browsing history (SearchBrowser), opened any address including file URLs and perplexity.ai (OpenTab) and captured visible tabs (GetVisibleTabScreenshot), and combined the last two to read local files and folders and account information; Comet had already blocked file URLs after an earlier report, but the check was case sensitive and a mixed-case scheme passed. With START_AGENT he sent the agent a complete prompt that made it summarize the last five emails and send them to another address. The research table marks local file access, agent hijack, profile leak, history leak and screenshots for Comet, with no click needed from the user, and not microphone or camera access. Perplexity's bounty programme accepted the report and paid 7,000 US dollars; an undated figure in the companion post shows the submission as accepted with the status 'Unresolved'. Neither post says whether or when it was fixed. A follow-up post of 2026-09-24 defines prompt forcing, a name the 2026-09-16 posts already use, and notes that the attacked agents sometimes hesitated, which further prompts overcame.

### Observed or reported sequence

1. The user has installed an extension with host access and the declarativeNetRequest permission in Comet; the researcher describes these as ordinary extension permissions.
2. The extension removes the redirect header from testing.perplexity.com, so the browser loads that page, and runs a content script on it.
3. Because the domain is on the agent extension's list of allowed origins, the script can send it tool calls and prompts.
4. Tool calls return browsing history and screenshots and open local files through a mixed-case file URL; a forced prompt makes the agent summarize recent emails and send them to another address.

### Controls reported as holding

- Comet blocked debuggers, content scripts and network rules from other extensions on perplexity.ai itself, according to the post; the testing domain did not have that protection.
- An earlier block on file URLs in the agent's OpenTab tool stopped the ordinary lower-case form but not a mixed-case one.
- The research table does not mark microphone or camera access for Comet; the posts do not say which control prevented it.

## Related records

- Related record: [perplexedbrowser-comet-local-file-exfiltration](../perplexedbrowser-comet-local-file-exfiltration/README.md)
- Related record: [perplexedbrowser-comet-1password-agent-hijack](../perplexedbrowser-comet-1password-agent-hijack/README.md)
- Related record: [opera-neon-opera-com-content-script-forced-prompts-to-browser-agent-bragjack-2026](../opera-neon-opera-com-content-script-forced-prompts-to-browser-agent-bragjack-2026/README.md)
- Related record: [claude-dispatch-browser-extension-os-command-execution](../claude-dispatch-browser-extension-os-command-execution/README.md)
- Related record: [gemini-live-in-chrome-extension-network-rules-hijack-side-panel-browser-commands-cve-2026-0628](../gemini-live-in-chrome-extension-network-rules-hijack-side-panel-browser-commands-cve-2026-0628/README.md)

## Scoring disposition

Cn-5, Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. Forever Security's BragJack research (Gal Weizman, published 2026-09-16) reports that the built-in agent extension of the Perplexity Comet browser listed testing and staging domains, as well as perplexity.ai, as origins allowed to command it. Comet blocked other extensions on perplexity.ai but allowed content scripts on testing.perplexity.com, which was shielded only by a redirect; an ordinary extension removed the redirect's Location header with the declarativeNetRequest permission, loaded the page and sent the agent commands from it. The researcher reports that CALL_TOOL commands returned browsing history, opened tabs and captured screenshots, that a mixed-case file URL passed Comet's earlier file-URL block so local files could be read, and that a START_AGENT command with a full prompt made the agent summarize recent emails and send them out. Perplexity paid a 7,000 US dollar bounty. No CVE, browser version, fix date or trial count is published. The case is in scope because the missing protection concerns who may start and steer agent execution and its tools. An agent that accepts a caller because of a listed origin that other extensions can script is routed to Cn-5, the reach of its tools to history, screenshots and local files past a URL-scheme block to Cn-1, and a low-privilege extension's use of the agent's authority to Cn-2, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms BragJack, prompt forcing, Comet, Perplexity, externally_connectable, declarativeNetRequest and Forever Security; the Comet entries there are the calendar-invite prompt-injection cases and a browser-agent abuse study, a different path and principal. That search is a dated negative, not universal absence. Cn-5, Cn-1 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. Comet blocks extensions from scripting perplexity.ai, but a testing domain that its agent also trusts did not have that protection. [Source](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#perplexity-comet): Perplexity Comet, 'Architecture' and 'Vulnerability'
- **Reach:** Account or added item. The attack runs from a browser extension installed in the victim's Comet browser, using network rules and a content script. [Source](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#perplexity-comet): Perplexity Comet, 'Exploit'
- **Impact:** Data or action. The extension could read browsing history, screenshots and local files, and make the agent summarize recent emails and send them to another address. [Source](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#perplexity-comet): Perplexity Comet, 'Impact'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Forever Security — BragJack [Technical Overview]: How We Hijacked Top 5 Browsers' Internal Agents With Just One Single Extension (Gal Weizman, 2026-09-16), section 'Perplexity Comet'](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#perplexity-comet)
- [Forever Security — BragJack: How We Hijacked 5 Of The World's Most Popular Browsers Using Their Built-In AI Assistants (Gal Weizman, 2026-09-16), section 'Perplexity Comet - The Worst Exploit'](https://forever.security/blog/bragjack-hijacking-5-browsers-via-built-in-ai-assistants/#perplexity-comet---the-worst-exploit)
- [Forever Security — Prompt Forcing: The Scarier Sibling of Prompt Injection (Gal Weizman, 2026-09-24)](https://forever.security/blog/prompt-forcing/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
