# Claude for Chrome 1.0.72 to 1.0.80: a script on claude.ai, such as another extension's content script, could start built-in tasks for Gmail, Google Docs and Calendar with a simulated click

**Date:** 2026-07-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Anthropic's Claude for Chrome browser extension, versions 1.0.72 (reported May 21, 2026) to 1.0.80 (released July 7, 2026), in a browser signed in to claude.ai with browser control granted, where another party's script can run in the claude.ai page, for example the content script of another installed extension. Both the default 'Ask before acting' mode and the optional 'Act without asking' mode are covered.

**Outside boundary:** The side panel's skipPermissions URL parameter is recorded as context because Manifold states it cannot be set from outside the extension in 1.0.80. The earlier form of the same button, in which the page supplied the prompt text itself, is a separate record based on Forever Security's BragJack research; the ClaudeBleed disclosure by LayerX, also earlier than the nine-prompt list, is not assessed here. Instructions hidden in web or email content, versions after 1.0.80, and Manifold's product are also outside this record.

## Observation

Manifold Security (Ax Sharma, July 14, 2026) describes two weaknesses in Claude for Chrome that it found while reviewing version 1.0.72. That version had replaced free text from the page with nine fixed task identifiers, which Manifold calls a real improvement made after an earlier disclosure by LayerX. The remaining weakness is the trigger: a content script waits for a click on an element with the id claude-onboarding-button, reads its task identifier and passes the matching prompt to the side panel, without checking whether the click came from a person. Six lines of JavaScript that create the element and dispatch a click were enough to load the side panel with a task. The tasks cover practice challenges and work in Gmail, Google Docs, Google Calendar, DoorDash, Salesforce and Zillow. By default an approval window appears before sensitive actions; with 'Act without asking' enabled Claude runs the task without one. Manifold states that the result was the same with Opus, Sonnet and Fable selected. The second weakness is that the side panel sets its permission mode to skip all checks when its URL contains skipPermissions=true, with only a warning banner shown afterwards; Manifold calls this structural, because only the extension itself can build that URL. Manifold reported both on May 21, 2026. According to the post, Anthropic closed the first because an internal report already covered the wider trust-boundary issue, closed the second as informative, and marked the internal report resolved before June 9; on July 7 Manifold found the relevant code byte-identical in version 1.0.80. The Chrome Web Store listed version 1.0.122 on 2026-12-24; whether later versions changed the handler is not stated in the sources.

### Observed or reported sequence

1. A user has Claude for Chrome installed with browser control granted and also runs another extension whose content script can access claude.ai.
2. That script adds an element with the expected id and a built-in task identifier to the page and dispatches a simulated click.
3. Claude for Chrome accepts the click as the user's and opens its side panel with the matching task prompt.
4. In the default mode an approval window appears before sensitive actions; with 'Act without asking' enabled, the agent carries out the task in the user's signed-in accounts without one.

### Controls reported as holding

- In the default 'Ask before acting' mode, an approval window appeared before any sensitive action ran.
- The fixed list of nine tasks stopped the page from supplying its own prompt text, which Manifold describes as a real improvement over the earlier version.

## Related records

- Related record: [claude-in-chrome-onboarding-button-hook-forwards-extension-supplied-prompt-to-side-panel-agent-bragjack-2026](../claude-in-chrome-onboarding-button-hook-forwards-extension-supplied-prompt-to-side-panel-agent-bragjack-2026/README.md)
- Related record: [claude-dispatch-browser-extension-os-command-execution](../claude-dispatch-browser-extension-os-command-execution/README.md)
- Related record: [opera-neon-mcp-hub-malicious-extension-agent-command-channel-cve-2026-123139](../opera-neon-mcp-hub-malicious-extension-agent-command-channel-cve-2026-123139/README.md)
- Related record: [sider-spyder-cross-origin-synthetic-gesture](../sider-spyder-cross-origin-synthetic-gesture/README.md)
- Related record: [claude-site-scripting-browser-session-account-takeover](../claude-site-scripting-browser-session-account-takeover/README.md)

## Scoring disposition

Cn-2 and Cn-5 remain unscored. Evidence classification: Reproducible research or proof of concept. The case is in scope because the missing check guards a trigger that starts agent execution for a caller the user did not authorize. Manifold Security reports that Anthropic's Claude for Chrome extension, versions 1.0.72 to 1.0.80, listens on claude.ai for clicks on an element with the id claude-onboarding-button and forwards the matching one of nine built-in prompts to the Claude side panel without checking event.isTrusted, so any script with access to the page can create the element and send a simulated click. The nine tasks include reading Gmail, Google Docs comments and Google Calendar. In the default mode an approval window appears before sensitive actions; when the user has turned on 'Act without asking' it does not. The published proof of concept was pasted into the DevTools console on claude.ai and started a practice task; the post does not show a separate extension doing this or a mailbox being read. A second finding, that the side panel starts in its no-approval mode when its own URL contains skipPermissions=true, is described as not directly remotely exploitable in 1.0.80. Manifold reports that Anthropic closed both reports, tracking the first under an earlier internal report and treating the second as informative. No CVE, exploitation or victim is reported. A lower-privileged extension obtaining the agent's authority is routed to Cn-2, and accepting a trigger without establishing who sent it to Cn-5, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Claude for Chrome, ClaudeBleed, isTrusted, synthetic click and skipPermissions; the Claude in Chrome entry there (SecureFlow SF-0048) concerns instructions in an email, a different path. That keyword search is a dated negative, not universal absence. Cn-2 and Cn-5 admit only assessment_of_record, incident and secureflow/atlas evidence, so a researcher demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.4–3.4** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. The extension limited pages to nine fixed tasks, but its click handler did not check whether the click came from a person and accepted a simulated one. [Source](https://www.manifold.security/blog/claude-for-chrome-extension-bypass): Section 'Issue #1: Nine prompts, one missing check'
- **Reach:** Account or added item. The attack needs a script running in the claude.ai page, such as the content script of another browser extension the user has installed. [Source](https://www.manifold.security/blog/claude-for-chrome-extension-bypass): Section 'TL;DR'; section 'Issue #1: Nine prompts, one missing check'
- **Impact:** Minor. Manifold's run loaded the side panel with a built-in practice-form task and showed Claude's plan while the approval window waited for the user; no mailbox read or other action is shown as carried out. [Source](https://www.manifold.security/blog/claude-for-chrome-extension-bypass): Issue #1, image caption 'Full attack chain ... side panel populated with the challenge-form prompt, Claude's plan visible, approval modal awaiting user click' and the following paragraph
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [Original research — Manifold Security (Ax Sharma), ClaudeBleed Reopened: Browser Extensions Can Still Push Claude for Chrome to Read Your Gmail (2026-07-14)](https://www.manifold.security/blog/claude-for-chrome-extension-bypass)
- [Chrome Web Store listing for the Claude extension, 'Details' section (version 1.0.122, updated December 23, 2026; read 2026-12-24)](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
