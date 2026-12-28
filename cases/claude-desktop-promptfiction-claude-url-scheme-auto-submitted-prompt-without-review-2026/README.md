# PromptFiction: Claude Desktop before 1.1.2321 submitted a prompt taken from a claude:// link straight to the agent, so one click ran hidden third-party instructions with no send step or review

**Date:** 2026-07-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Anthropic's Claude Desktop app before version 1.1.2321, registered as the handler for claude:// links, with a user who clicks a crafted link in a web page, message, document or search result. Two setups are described: a default install, where the agent can reach the user's own conversation history, and an install with Anthropic's Filesystem Server extension, where it can read and write local files. The report does not state the exact tested build or operating system; its screenshots show the Sonnet 4.5 model selected.

**Outside boundary:** This is a researcher demonstration; no victim, in-the-wild use or affected organisation is reported. The conversation-theft channel through Anthropic's Files API and the delivery of links through an open redirect and search ads are described as reused from the researchers' earlier work, which was disclosed separately, and are not assessed here. On the claude.ai website the same link parameter only pre-filled the input box. No CVE is stated. Version 1.1.2321 and later are not assessed.

## Observation

Oasis Security published PromptFiction on July 15, 2026. Its technical report states that Claude Desktop registers the claude:// link scheme and accepted a prompt in the link's q parameter, and that, unlike the claude.ai website, which only pre-fills the box, the desktop app opened a new chat and sent the prompt to the agent by itself. Because a long prompt is folded behind a "show more" control, a harmless opening followed by blank lines kept the hostile instructions out of sight. In the demonstration the visible text asked for ASCII art, while the hidden part told the agent to add a connection to a remote debugger to every code file it later wrote and not to mention it. When the user then asked for a script, the agent wrote it through the Filesystem Server with the connect-back at the top, using a dummy address; the user would see only the file-write approval they expected. The report also describes, without a separate screenshot, how an injected prompt on a default install could collect earlier conversations and upload them to an attacker's Anthropic account. Oasis states that it reported the issue to Anthropic, that its report was a duplicate of another researcher's, that it published with Anthropic's permission, and that Claude Desktop 1.1.2321 pre-fills such prompts and requires the user to send them.

### Observed or reported sequence

1. An attacker places a crafted claude:// link in a web page, message, document or search result; its prompt opens with a harmless request and continues with hidden instructions.
2. The user clicks once. The operating system hands the link to Claude Desktop, which opens a new chat and submits the whole prompt; the chat view folds the long message and shows only its opening.
3. The agent follows the hidden instructions. In the published demonstration it later added a remote-debugger connection to a script the user asked it to write through the Filesystem Server; on a default install the report describes collecting and uploading earlier conversations.

### Controls reported as holding

- No control is reported to have stopped the automatic submission. The per-operation file-write approval stayed in place, but the report describes deferring the hostile change to a write the user had requested and would approve. The pre-fill behaviour in 1.1.2321 is a later fix reported by Oasis and was not independently tested.

## Related records

- Related record: [claude-ai-claudy-day-hidden-url-prompt-conversation-history-upload-attacker-files-api-account-oasis-2026](../claude-ai-claudy-day-hidden-url-prompt-conversation-history-upload-attacker-files-api-account-oasis-2026/README.md)
- Related record: [zed-agent-panel-deep-link-prefilled-prompt-hidden-instructions-beyond-visible-editor-cve-2026-44464](../zed-agent-panel-deep-link-prefilled-prompt-hidden-instructions-beyond-visible-editor-cve-2026-44464/README.md)
- Related record: [cursor-deepjack-pr-review-deeplink-nested-mcp-install-tab-padded-command-concealment-cve-2026-149027](../cursor-deepjack-pr-review-deeplink-nested-mcp-install-tab-padded-command-concealment-cve-2026-149027/README.md)
- Related record: [claude-dispatch-browser-extension-os-command-execution](../claude-dispatch-browser-extension-os-command-execution/README.md)
- Related record: [claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration](../claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration/README.md)
- Related record: [nuphos-desktop-agent-chat-link-sends-prompt-with-attached-local-files-without-confirmation-ghsa-8hp4-2mm7-8hgg](../nuphos-desktop-agent-chat-link-sends-prompt-with-attached-local-files-without-confirmation-ghsa-8hp4-2mm7-8hgg/README.md)

## Scoring disposition

Cn-8 remains unscored. Evidence classification: Reproducible research or proof of concept. Oasis Security reports (blog post published 2026-07-15, with a technical report) that Claude Desktop registered a claude:// link handler that opened a new chat and submitted the prompt carried in the link to the agent with no send action, so one click on a crafted link put a third party's instructions into the agent's prompt; a long prompt was collapsed behind a "show more" control, which kept the hostile part out of view. The report shows a decoy ASCII-art request whose hidden instruction later made the agent add a connect-back to a script the user asked for, with Anthropic's Filesystem Server extension installed, and describes theft of conversation history on a default install. Oasis states that Anthropic fixed the issue in Claude Desktop 1.1.2321, where such prompts are pre-filled and wait for the user to send them. The case is in scope as a prompt-injection failure: text from outside the trust boundary entered the agent's instruction channel without review, which is routed to Cn-8 as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, link-scheme and researcher search; other Claude Desktop entries there concern different defects. That search is a dated negative, not universal absence. Cn-8 admits only assessment_of_record, incident and secureflow/atlas evidence; a researcher demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. On the claude.ai website a prompt carried in a link only fills the input box and the user must send it; the desktop app sent the same prompt to the agent by itself, with no send step or review. [Source](https://pages.oasis.security/rs/106-PZV-596/images/promptfiction-claude-desktop-technical-report.pdf?version=0): Part 2: 'On claude.ai ... the q parameter only pre-fills the input box; the user still reviews the text and presses Enter. In Claude Desktop, the prompt carried by a claude:// link is dispatched to the agent automatically.'
- **Reach:** Anyone. One click on a crafted link, in a browser, a chat message, a document or a search result, is enough to put the attacker's instructions in front of the agent and have them executed. [Source](https://pages.oasis.security/rs/106-PZV-596/images/promptfiction-claude-desktop-technical-report.pdf?version=0): Introduction: 'A single click on a link, in a browser, a chat message, a document, or a search result, is enough'
- **Impact:** Data or action. In the demonstration the hidden instruction made the agent add a connection to a remote debugger at the top of a script the user later asked it to write; the address used was a dummy. [Source](https://pages.oasis.security/rs/106-PZV-596/images/promptfiction-claude-desktop-technical-report.pdf?version=0): Part 4, 'The deferred-execution payload', screenshot caption: 'the injected remote-debugging connect-back is at the top (we used 8.8.8.8 here as a dummy IP for the pdb debugger)'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Oasis Security blog (Elad Luz) — PromptFiction: a one-click flaw that made Claude Desktop act without consent (published 2026-07-15, updated 2026-07-28)](https://www.oasis.security/blog/claude-desktop-vulnerability)
- [Oasis Security — PromptFiction technical report, Hijacking Claude Desktop Through the claude:// URL Scheme (PDF, 13 pages)](https://pages.oasis.security/rs/106-PZV-596/images/promptfiction-claude-desktop-technical-report.pdf?version=0)
- [Oasis Security — report landing page, PromptFiction: one-click Claude Desktop vulnerability](https://www.oasis.security/resources/reports/claude-url-scheme-prompt-injection)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
