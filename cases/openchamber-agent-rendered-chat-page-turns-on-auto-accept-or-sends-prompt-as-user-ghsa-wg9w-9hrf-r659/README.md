# OpenChamber before 2.10.2: script in a page the agent shows in chat could switch the session to automatic approval, or in VS Code send the model a prompt as the user (GHSA-wg9w-9hrf-r659, GHSA-rjxj-c577-h9vh)

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenChamber before 2.10.2 with a chat session in which the agent renders an HTML page in the conversation. The automatic-approval path is described for the desktop app, the browser and mobile web app and the VS Code extension (package @openchamber/web); the prompt path only for the VS Code extension (package @openchamber/vscode). The attacker is anyone whose content can shape the page the agent renders, such as a repository file, a fetched web page or a tool result. No deployment, model or user is identified.

**Outside boundary:** Neither advisory was tested against a running app, and no exploitation, victim or CVE is stated. How often a model can be led to render a page with an attacker's script is not measured. The advisories were checked at versions 2.8.2 and 2.9.1; the first affected version is not stated. The repository code paths in the related OpenChamber records concern different controls and are not assessed here. The fixes were not independently tested.

## Observation

OpenChamber lets the agent show an HTML page inside the chat, in a frame that may run scripts. Two repository advisories published on December 16, 2026 describe how such a page could act as the user. GHSA-wg9w-9hrf-r659 (high): the frame forwards real key presses to the application as messages, but a script in the page can post the same message without a key press. The application checked only that the message came from the frame and that the combination included Cmd or Ctrl, and then replayed it as a shortcut. One default shortcut cycles the permission mode of the session from ask through safety to auto, after which later tool requests run without an approval prompt. GHSA-rjxj-c577-h9vh (high): in the VS Code extension, the listeners between the webview and the extension did not check who sent a message, so the page could post the command createSessionWithPrompt and send a prompt with the user's current provider, model and agent. The page could also answer pending internal requests with forged data. Both advisories say that the findings were verified by reading the code, at versions 2.8.2 and 2.9.1, and not run against a live app. Version 2.10.2, released the same day, is listed as fixed for both. Its release notes say that embedded pages can no longer trigger app shortcuts, and the tagged source of the VS Code message bridge now checks the origin and the source window of each message.

### Observed or reported sequence

1. Content that reached the model, such as a repository file, web page or tool result, leads the agent to render a page in chat that contains the attacker's script (GHSA-wg9w-9hrf-r659, Impact).
2. In any affected app, the script posts imitated key messages for the shortcut that changes the permission mode, and the application replays them until the session accepts tool requests automatically (GHSA-wg9w-9hrf-r659, Proof of concept, steps 1 to 5).
3. In the VS Code extension, the script can instead post a command that sends a prompt to the model as the user, without a question to the user (GHSA-rjxj-c577-h9vh, Proof of concept, steps 1 to 3).
4. Later tool requests in the session can then run without approval, or the agent works on a prompt the user never wrote (Impact sections of both advisories).

### Controls reported as holding

- None observed. The frame's sandbox and the check that a key message came from the frame were in place, but the advisories state that they did not stop the page from posting accepted messages. Version 2.10.2 is listed as fixed and was not independently tested.

## Related records

- Related record: [openchamber-saved-agent-workflow-listing-evaluates-repository-code-in-server-process-ghsa-j9rj-mjxr-7w6v](../openchamber-saved-agent-workflow-listing-evaluates-repository-code-in-server-process-ghsa-j9rj-mjxr-7w6v/README.md)
- Related record: [openchamber-repository-plugins-and-mcp-servers-run-without-or-past-folder-trust-check-ghsa-gmww-48pp-r4w5](../openchamber-repository-plugins-and-mcp-servers-run-without-or-past-folder-trust-check-ghsa-gmww-48pp-r4w5/README.md)
- Related record: [open-webui-cross-origin-window-messages-set-and-submit-prompt-without-confirmation-cve-2026-54007](../open-webui-cross-origin-window-messages-set-and-submit-prompt-without-confirmation-cve-2026-54007/README.md)
- Related record: [open-webui-browser-tab-preview-path-lets-previewed-page-run-commands-on-agent-terminal-server-cve-2026-154786](../open-webui-browser-tab-preview-path-lets-previewed-page-run-commands-on-agent-terminal-server-cve-2026-154786/README.md)
- Related record: [fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9](../fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9/README.md)
- Related record: [openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j](../openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j/README.md)

## Scoring disposition

Cn-2 and Cn-8 remain unscored. Evidence classification: Advisory. Two openchamber/openchamber repository advisories published 2026-12-16, both rated high and without a CVE, describe one boundary: a web page that the agent renders in chat is untrusted content, but the application accepted window messages from it as if the user had acted. GHSA-wg9w-9hrf-r659 (@openchamber/web before 2.10.2, CWE-1021) states that the page could imitate a keyboard shortcut and switch the session's permission mode to auto-accept, so later tool calls run without an approval prompt. GHSA-rjxj-c577-h9vh (@openchamber/vscode before 2.10.2, CWE-346) states that in the VS Code extension the page could post a command that sends a prompt to the model as the user. The case is in scope because the missing checks guard the control of agent execution and tool approval. The switch to automatic approval is routed to Cn-2 (bypass of an approval workflow), and rendered content gaining the user's authority over the agent to Cn-8, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (OpenChamber, auto-accept, postMessage and both advisory identifiers); that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence. Both advisories were verified by reading the code and not by a run, so under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-2):** Skipped or mostly failed. The frame script tests that key presses are real, but the host replays messages the page posts itself, and nothing on that path tests whether they are trusted. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-wg9w-9hrf-r659): Summary; Proof of concept, steps 1 to 4
- **Reach:** Anyone. The rendered page can come from any content that reached the model, such as a repository file, a fetched web page or a tool result. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-wg9w-9hrf-r659): Impact, first sentence
- **Impact:** Data or action. The page can switch the session's permission mode to automatic approval without any key press or click by the user. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-wg9w-9hrf-r659): Impact, first sentence; Proof of concept, step 5
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [openchamber/openchamber repository security advisory GHSA-wg9w-9hrf-r659 — A rendered HTML page in chat can switch the session to auto-accept permissions (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-wg9w-9hrf-r659)
- [openchamber/openchamber repository security advisory GHSA-rjxj-c577-h9vh — The VS Code webview message bridge accepts commands from any frame, so a rendered page can send a prompt as the user (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-rjxj-c577-h9vh)
- [openchamber/openchamber release v2.10.2 (published 2026-12-16)](https://github.com/openchamber/openchamber/releases/tag/v2.10.2)
- [openchamber/openchamber source at tag v2.10.2 — packages/vscode/webview/api/bridge.ts, message listener (lines 95-100)](https://github.com/openchamber/openchamber/blob/v2.10.2/packages/vscode/webview/api/bridge.ts#L95-L100)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
