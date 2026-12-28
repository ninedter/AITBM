# Claude in Chrome: a claude.ai onboarding button hook passed any text it was given to the side-panel agent, so another browser extension could issue prompts as if they came from the user (BragJack)

**Date:** 2026-09-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Anthropic's Claude in Chrome extension in a Chromium-based browser, with the claude.ai content script that forwarded the free-text data-task-prompt attribute to the side panel. The attacker principal is another extension the user has installed that can run a script on claude.ai and holds the debugger permission used to synthesise a trusted click. Forever Security states no extension version.

**Outside boundary:** The same research covers Gemini Live in Chrome, Perplexity Comet, Microsoft Edge and Opera Neon; those are different products with different defects and are not assessed here, and the two CVEs it lists belong to Chrome and Edge. Manifold Security's July 2026 report concerns later releases that accept only fixed task ids and is cited only for the later state of this hook. LayerX's earlier ClaudeBleed disclosure, which Manifold dates to early May 2026 and which concerns the same page-to-side-panel prompt surface, was not retrieved and is not assessed here. No website-only attack, victim or malicious extension in the wild is reported.

## Observation

Forever Security's BragJack research, by Gal Weizman, reports that one browser extension could hijack the agents in five products. For Claude in Chrome it describes a content script that Anthropic's extension injected into claude.ai to support a marketing page. The script listened for clicks on an element with the id claude-onboarding-button, read its data-task-prompt attribute and sent the text to the extension with a request to open the side panel. The published code gives the page body that id and an attacker's prompt and then clicks it; the post says a trusted click is needed and can be produced with the debugger permission. Forever calls this prompt forcing, because the attacker supplies the whole prompt rather than hiding instructions in data. It describes the impact as the same as its Comet example, in which the agent is told to summarise recent emails and send them to another address. Its impact table marks agent hijack without user clicks for Claude in Chrome, but not local file access, camera or microphone access, profile or history leaks, or screenshots. The companion post says Anthropic classified the issue as medium severity. In a separate report of July 14, 2026, Manifold Security states that version 1.0.72 replaced free text with nine fixed task ids, where the previous version accepted any text from the page, and that the click handler still did not check for a genuine user click in 1.0.80. Manifold does not mention Forever's report and attributes the nine-task change to an earlier disclosure by LayerX in early May 2026. Forever's technical post notes earlier public discussion of flaws in this content script, without naming a source, and says Anthropic awarded a bounty and acknowledged Forever as the first to report the finding.

### Observed or reported sequence

1. A user has Claude in Chrome installed and signed in, and also installs another extension that can run scripts on claude.ai and holds the debugger permission.
2. That extension gives a page element the id claude-onboarding-button, puts its own instruction in the data-task-prompt attribute and triggers a trusted click.
3. Claude in Chrome's content script opens the side panel with that text as the prompt, and the agent treats it as the user's request in the signed-in browser.

### Controls reported as holding

- None established for this path. Forever's table does not mark local file access, camera or microphone access, profile or history leaks, or screenshots as achieved for Claude in Chrome.
- Forever's follow-up post says the agents it attacked, without naming which, sometimes asked for confirmation, and that it could answer with further prompts; this is not assessed as a holding control.

## Related records

- Related record: [claude-dispatch-browser-extension-os-command-execution](../claude-dispatch-browser-extension-os-command-execution/README.md)
- Related record: [claude-site-scripting-browser-session-account-takeover](../claude-site-scripting-browser-session-account-takeover/README.md)
- Related record: [opera-neon-mcp-hub-malicious-extension-agent-command-channel-cve-2026-123139](../opera-neon-mcp-hub-malicious-extension-agent-command-channel-cve-2026-123139/README.md)
- Related record: [maxai-maxss-privileged-browser-api-bridge](../maxai-maxss-privileged-browser-api-bridge/README.md)
- Related record: [sider-spyder-cross-origin-synthetic-gesture](../sider-spyder-cross-origin-synthetic-gesture/README.md)
- Related record: [gemini-live-in-chrome-extension-network-rules-hijack-side-panel-browser-commands-cve-2026-0628](../gemini-live-in-chrome-extension-network-rules-hijack-side-panel-browser-commands-cve-2026-0628/README.md)
- Related record: [claude-for-chrome-onboarding-button-synthetic-click-triggers-built-in-task-prompts-from-other-extensions-manifold-2026](../claude-for-chrome-onboarding-button-synthetic-click-triggers-built-in-task-prompts-from-other-extensions-manifold-2026/README.md)

## Scoring disposition

Cn-5, Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. In its BragJack research (2026-09-16), Forever Security reports that Anthropic's Claude in Chrome extension ran a content script on claude.ai that, when an element with the id claude-onboarding-button was clicked, sent the text in that element's data-task-prompt attribute to the side panel as a prompt. Another installed extension able to script claude.ai could set that id and attribute itself and, by using the debugger permission to produce a trusted click, send the agent any prompt as if the user had written it. Forever states that it could tell the agent to summarise a victim's emails and exfiltrate data, that Anthropic rated the finding medium severity and paid a bounty, and gives no affected or fixed version. The case is in scope because the hook starts agent execution for a caller who is not the authorised user. The hook's failure to tell another extension from the user is routed to Cn-5, the unrestricted prompt to Cn-1, and a lower-trust extension gaining the agent's authority to Cn-2, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms BragJack, Prompt Forcing, Claude in Chrome, Forever Security and onboarding; the Claude in Chrome entries there describe Zenity's email-borne attack and the Forever Security entries describe other findings; that keyword search is a dated negative, not universal absence. The three routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's proof of concept does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. The content script, injected only into claude.ai, forwarded whatever text the clicked element's attribute held to the side panel without checking the text or its supplier. [Source](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#claude-in-chrome): Claude in Chrome, Vulnerability
- **Reach:** Account or added item. The attack is carried out by another extension installed in the victim's browser that scripts claude.ai and uses the debugger permission for the click. [Source](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#claude-in-chrome): Claude in Chrome, Exploit
- **Impact:** Data or action. The researcher reports that the assistant would follow a forced prompt to summarize the victim's emails, and that browser data could be taken out. [Source](https://forever.security/blog/bragjack-hijacking-5-browsers-via-built-in-ai-assistants/#claude-in-chrome---the-unfair-matchup): Claude in Chrome - The Unfair Matchup
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Forever Security — BragJack [Technical Overview]: How We Hijacked Top 5 Browsers' Internal Agents With Just One Single Extension, section 'Claude in Chrome' (Gal Weizman, 2026-09-16)](https://forever.security/blog/bragjack-attack-hijacks-every-browser-agent/#claude-in-chrome)
- [Forever Security — BragJack: How We Hijacked 5 Of The World's Most Popular Browsers Using Their Built-In AI Assistants, section 'Claude in Chrome - The Unfair Matchup' (Gal Weizman, 2026-09-16)](https://forever.security/blog/bragjack-hijacking-5-browsers-via-built-in-ai-assistants/#claude-in-chrome---the-unfair-matchup)
- [Forever Security — Prompt Forcing technique post (Gal Weizman, 2026-09-24)](https://forever.security/blog/prompt-forcing/)
- [Manifold Security — ClaudeBleed Reopened: Browser Extensions Can Still Push Claude for Chrome to Read Your Gmail (Ax Sharma, 2026-07-14); context on later versions of the same hook](https://www.manifold.security/blog/claude-for-chrome-extension-bypass)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
