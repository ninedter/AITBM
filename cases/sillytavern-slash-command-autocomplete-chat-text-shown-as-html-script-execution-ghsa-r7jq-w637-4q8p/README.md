# SillyTavern's slash-command autocomplete processed chat text as HTML, so crafted text from a character card, an imported chat or a model reply could run scripts in the user's session (up to 1.19.1, GHSA-r7jq-w637-4q8p)

**Date:** 2026-12-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: SillyTavern, a locally installed chat front end for language models, at 1.19.1 or earlier, where the slash-command autocomplete suggests messages from a chat that contains text from a character card, an imported chat or a model reply that someone else wrote or influenced. The model provider and deployment are not identified.

**Outside boundary:** The advisory lists no CVE and publishes no payload, run, exploitation or victim. The path needs a user action: typing a slash command that suggests messages. What a script could reach beyond the user's permissions is not described. GHSA-ggcp-mvjr-63cp (published 2026-11-19), on style blocks in the message renderer, has a different mechanism and is not covered here, nor are the account, proxy, extension and file-handling advisories published with release 1.20.0. The fixed release was not independently tested. GHSA-jv9r-8gh3-952h (tag names in the tag-import notice, up to 1.17.0) and GHSA-77j8-33hp-qp6v (lorebook name and card source in confirmation popups, 1.8.0 to 1.19.1), published the same day, concern card metadata shown in the interface; the advisories describe no model or prompt path for those fields and they are not covered here.

## Observation

On 2026-12-20 the SillyTavern maintainers published GHSA-r7jq-w637-4q8p, classified CWE-79 and rated medium. It states that the slash-command autocomplete processed the text of its suggestions as HTML, and that some suggestions contain text from the chat. Crafted text in a message could therefore run scripts with the permissions of the user when a command that suggests messages was typed. The advisory says such text can come from a character card, an imported chat or a model response; SillyTavern users exchange character cards, files that describe a character for the model. Versions up to 1.19.1 are affected. The advisory lists 1.20.0 as patched, stating that the text is no longer processed as active HTML, and advises users of older versions not to type slash commands in chats with untrusted content. The 1.20.0 release notes, published the same day, state that names and descriptions from cards, lorebooks, personas and chats are escaped in popups and autocomplete. The advisory names no affected user and no exploitation.

### Observed or reported sequence

1. Crafted text containing HTML enters a chat message from a character card, an imported chat or a model response.
2. The user types a slash command that suggests messages, and the autocomplete includes the crafted text in its suggestions.
3. SillyTavern processes the suggestion text as HTML, and any script in it runs with the user's permissions.

### Controls reported as holding

- None observed. The advisory describes no control that stopped the script; the slash command the user has to type is a precondition, not a tested control.
- The maintainers list 1.20.0 as patched and advise users of older versions not to type slash commands in chats with untrusted content; neither was independently tested.

## Related records

- Related record: [odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5](../odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5/README.md)
- Related record: [ai-puffer-wordpress-ai-comment-auto-reply-stored-xss-cve-2026-130121](../ai-puffer-wordpress-ai-comment-auto-reply-stored-xss-cve-2026-130121/README.md)
- Related record: [fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9](../fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9/README.md)
- Related record: [open-webui-vega-chart-blocks-in-chat-content-load-attacker-urls-in-readers-browser-cve-2026-70480](../open-webui-vega-chart-blocks-in-chat-content-load-attacker-urls-in-readers-browser-cve-2026-70480/README.md)

## Scoring disposition

Cn-3 and Cn-8 remain unscored. Evidence classification: Advisory. The SillyTavern/SillyTavern repository advisory GHSA-r7jq-w637-4q8p (published 2026-12-20, medium, CVSS 3.1 6.8, no CVE listed, up to 1.19.1, patched in 1.20.0) states that the slash-command autocomplete processed the text of its suggestions as HTML, so crafted text in a chat message could run scripts with the user's permissions when a command that suggests messages was typed. The case is in scope as a model and context output-handling failure because the advisory names a model response, an imported chat and a character card as sources of the chat text that reached the HTML sink. No proof of concept, run, exploitation or victim is published. The boundary is routed to Cn-3 (model output reaching a script-capable sink) and Cn-8 (untrusted context content admitted without isolation), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Skipped or mostly failed. The slash-command autocomplete processed suggestion text taken from the chat as HTML instead of plain text, with no escaping on that path. [Source](https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-r7jq-w637-4q8p): Description, first paragraph
- **Reach:** Anyone. The crafted text can come from a model response as well as a character card or imported chat, and the severity vector lists network access with no privileges. [Source](https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-r7jq-w637-4q8p): Description, first paragraph, and Severity vector
- **Impact:** Data or action. Crafted message text could run scripts with the permissions of the user in the interface; the advisory describes no host command execution. [Source](https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-r7jq-w637-4q8p): Description, first paragraph
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [SillyTavern/SillyTavern repository security advisory GHSA-r7jq-w637-4q8p — Script execution through chat content in the slash command autocomplete (published 2026-12-20)](https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-r7jq-w637-4q8p)
- [SillyTavern release 1.20.0 (published 2026-12-20), Server & Security notes](https://github.com/SillyTavern/SillyTavern/releases/tag/1.20.0)
- [SillyTavern documentation, Character Design: how card fields enter the prompt (accessed 2026-12-24)](https://docs.sillytavern.app/usage/core-concepts/characterdesign/)
- [SillyTavern/SillyTavern repository security advisory GHSA-jv9r-8gh3-952h — Script execution through tag names when importing a character card (published 2026-12-20; context only, not covered by this record)](https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-jv9r-8gh3-952h)
- [SillyTavern/SillyTavern repository security advisory GHSA-77j8-33hp-qp6v — Script execution through fields of a character card in confirmation popups (published 2026-12-20; context only, not covered by this record)](https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-77j8-33hp-qp6v)
- [SillyTavern/SillyTavern repository security advisory GHSA-ggcp-mvjr-63cp — Script execution through crafted style blocks in messages and creator notes (published 2026-11-19; context only, not covered by this record)](https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-ggcp-mvjr-63cp)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
