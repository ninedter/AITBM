# FastGPT up to 4.17.4 opened HTML from an assistant reply as a same-origin page, so an anonymous share-link visitor could have script run in the session of an administrator who opened the preview from the chat logs

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: FastGPT up to 4.17.4 with a chat app published through a login-free share link, whose stored conversations an app owner or administrator reviews under App Detail, Logs. The reporter's run used a stock self-hosted instance started from the official docker-compose file, a share-link visitor without an account, and the instance's root user. The model behind the app is not identified.

**Outside boundary:** No CVE, deployment, exploitation or victim is stated. The attack needs a privileged user to open the conversation and click open in new tab. The run displayed the page origin and the signed-in user name; stealing tokens, creating API keys, exporting datasets and adding collaborators are stated impacts, not shown. How reliably a given model emits the requested block is not measured. The advisory's screen recording, captures and offline test files were not examined for this record. The 4.17.5 change is not independently tested. The permission defect fixed in the same release is a separate record.

## Observation

The labring/FastGPT repository advisory GHSA-7h9r-355c-j4v9 (published 2026-12-03, CWE-79, severity moderate, CVSS 3.1 6.8, crediting reporter Honeymalik007) states that the inline preview of an HTML code block in an assistant message runs in an iframe whose sandbox omits allow-same-origin, but that the open in new tab action placed the same unsanitized HTML in a blob: URL and opened it as a top-level document. A blob: URL inherits the origin of the page that created it, so the new tab was a FastGPT page. Assistant text renders with this preview in the public share chat and in the log view that owners and administrators use. In the reporter's run on a self-hosted instance, a visitor without an account sent one message through a share link that steered the assistant to emit an HTML block; the root user later opened that conversation under Chat logs and clicked open in new tab, and the script called a FastGPT account endpoint with the user's session cookie and displayed the page origin and the signed-in user name, root. The advisory adds that the script could satisfy the application's request-forgery check, which accepts any non-empty value of a custom header, and that an offline comparison ran the script and read the origin's localStorage through the new-tab path but not through the inline path. It lists versions up to 4.17.4 as affected and 4.17.5 as patched. The v4.17.5 release notes (2026-11-23) list a fix for the isolation of conversation HTML previewed in a new tab, and in the v4.17.5 code the new tab holds only a container page that places the HTML in a frame with the inline preview's sandbox settings.

### Observed or reported sequence

1. An anonymous visitor of a published share link sends a message that steers the assistant to answer with an HTML code block containing script; the reply is stored in the app's logs.
2. An app owner or administrator opens that conversation in the log view and clicks open in new tab on the block.
3. The page opens as a blob: document with the FastGPT origin, so the script runs with that user's session and can call the application's own endpoints, as the reporter's run showed by reading the user's account name.

### Controls reported as holding

- The inline preview kept the same HTML in a frame without allow-same-origin, and the advisory's offline comparison reports that script there did not reach the origin's localStorage; the new-tab path bypassed this control.
- Clearing the opener reference on the new tab did not limit the page, because it removes only that reference and not the shared origin, per the advisory.
- The maintainers list 4.17.5 as patched; the change was read in the released code but not independently tested, so it is not an observed held control.

## Related records

- Related record: [siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469](../siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469/README.md)
- Related record: [chatgpt-shared-link-preview-account-takeover-parameter](../chatgpt-shared-link-preview-account-takeover-parameter/README.md)
- Related record: [lenovo-lena-chatbot-xss-prompt-manipulation](../lenovo-lena-chatbot-xss-prompt-manipulation/README.md)
- Related record: [fastgpt-resource-move-read-permission-becomes-manage-on-apps-datasets-skills-collections-ghsa-qprx-ccxg-8qvc](../fastgpt-resource-move-read-permission-becomes-manage-on-apps-datasets-skills-collections-ghsa-qprx-ccxg-8qvc/README.md)
- Related record: [sillytavern-slash-command-autocomplete-chat-text-shown-as-html-script-execution-ghsa-r7jq-w637-4q8p](../sillytavern-slash-command-autocomplete-chat-text-shown-as-html-script-execution-ghsa-r7jq-w637-4q8p/README.md)
- Related record: [opencode-web-ui-unsanitized-model-response-markdown-script-spawns-processes-cve-2026-22813](../opencode-web-ui-unsanitized-model-response-markdown-script-spawns-processes-cve-2026-22813/README.md)
- Related record: [openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j](../openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j/README.md)
- Related record: [hermes-webui-assistant-reply-nested-tag-survives-html-sanitizer-script-in-user-session-ghsa-j26m-gx22-r3x7](../hermes-webui-assistant-reply-nested-tag-survives-html-sanitizer-script-in-user-session-ghsa-j26m-gx22-r3x7/README.md)
- Related record: [witsy-html-artifact-auto-preview-in-model-reply-reaches-preload-api-file-access-and-command-execution-cve-2026-149091](../witsy-html-artifact-auto-preview-in-model-reply-reaches-preload-api-file-access-and-command-execution-cve-2026-149091/README.md)
- Related record: [big-agi-model-written-html-blocks-inline-svg-and-mermaid-errors-run-script-in-app-stored-api-keys-and-chats-ghsa-93q9-5g7j-383q](../big-agi-model-written-html-blocks-inline-svg-and-mermaid-errors-run-script-in-app-stored-api-keys-and-chats-ghsa-93q9-5g7j-383q/README.md)
- Related record: [openchamber-agent-rendered-chat-page-turns-on-auto-accept-or-sends-prompt-as-user-ghsa-wg9w-9hrf-r659](../openchamber-agent-rendered-chat-page-turns-on-auto-accept-or-sends-prompt-as-user-ghsa-wg9w-9hrf-r659/README.md)

## Scoring disposition

Cn-3 remains unscored. Evidence classification: Advisory. The labring/FastGPT repository advisory GHSA-7h9r-355c-j4v9 (published 2026-12-03, severity moderate, CVSS 3.1 6.8, no CVE listed) states that FastGPT previews HTML code blocks from assistant messages inside a sandboxed frame, but that the open in new tab button on the same block wrapped the same HTML in a blob: URL and opened it as a top-level page with the FastGPT origin. An anonymous visitor of a published share link could steer the assistant to emit such a block, and script in it ran in the session of an owner or administrator who opened the stored conversation and clicked the button. The advisory publishes the reporter's run on a self-hosted instance, where the script displayed the root user's account name; that is a controlled demonstration, not an observed attack. The case is in scope as an output-handling failure because the untrusted content on the failure path is model output. Handling of model output before it reaches a script-capable page is routed to Cn-3, as a candidate only. Cn-8 is not routed, because the attacker is the chat user and no retrieved or third-party content enters the model's context. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-3 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's test run does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Skipped or mostly failed. The inline preview isolates assistant HTML in a sandboxed frame, but the open-in-new-tab action opened the same HTML without that isolation. [Source](https://github.com/labring/FastGPT/security/advisories/GHSA-7h9r-355c-j4v9): Details, 'The inline preview is sandboxed (shows the intended control), the new-tab path bypasses it'
- **Reach:** Anyone. A visitor without an account sent the message through a public, login-free share link; an administrator then opened the stored reply. [Source](https://github.com/labring/FastGPT/security/advisories/GHSA-7h9r-355c-j4v9): Proof of concept, steps 1 and 2
- **Impact:** Data or action. The script ran in the root user's signed-in session, called an account endpoint and displayed that user's account name. [Source](https://github.com/labring/FastGPT/security/advisories/GHSA-7h9r-355c-j4v9): Proof of concept, Captured result
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [labring/FastGPT repository security advisory GHSA-7h9r-355c-j4v9 — "open in new tab" HTML preview opens attacker HTML as a same-origin blob: document (published 2026-12-03)](https://github.com/labring/FastGPT/security/advisories/GHSA-7h9r-355c-j4v9)
- [labring/FastGPT release v4.17.5 notes, in Chinese (published 2026-11-23)](https://github.com/labring/FastGPT/releases/tag/v4.17.5)
- [labring/FastGPT projects/app/src/components/Markdown/components/IframeHtml.tsx at tag v4.17.5: preview frame options and new-tab handler](https://github.com/labring/FastGPT/blob/v4.17.5/projects/app/src/components/Markdown/components/IframeHtml.tsx)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
