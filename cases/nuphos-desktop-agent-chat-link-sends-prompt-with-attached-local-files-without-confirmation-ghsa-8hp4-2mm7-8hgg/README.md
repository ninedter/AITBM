# Nuphos Desktop let one opened link start an agent chat with someone else's instructions and upload the local files the link named, with no confirmation in the app (before 0.166.0, GHSA-8hp4-2mm7-8hgg)

**Date:** 2026-12-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Nuphos Desktop before 0.166.0 with a signed-in user, where a link opened from a web page, email or chat message targets the active account or names no team. The advisory reviewed releases from 0.72.0 through 0.153.1 and the main branch at commit 1e265b5f7. No deployment, model or agent runtime is identified.

**Outside boundary:** This is a maintainer advisory; it reports no exploitation or victim. The end-to-end path comes from source review: no installed build was run, no hosted service was used and no real files were sent. Whether an agent could forward the files outside the team was not tested. Links that switch to another signed-in account were already held as a draft. The local image thumbnails that the composer builds from a draft link are described in the advisory but are not part of the unconfirmed send. The fixed release is not independently tested.

## Observation

The nuphos/nuphos maintainers published GHSA-8hp4-2mm7-8hgg on 2026-12-13 (severity high, CVSS 3.1 7.1, CWE-939), crediting gavasques as reporter. Nuphos Desktop accepts nuphos://agent-chat links that carry a prompt, file or folder paths and an optional team. Unless the link itself asked for a draft, the app sent the prompt at once and uploaded every path the link named, including whole folders, which it zipped. Nothing checked that the user had chosen those paths. The app forced a draft only when opening the link switched to another signed-in account. The advisory states that a web page, email or chat message that gets the user to open one link, and to accept the browser's prompt to open Nuphos where one is shown, could upload files such as SSH keys or cloud credentials to the user's team storage and start an agent run with the attacker's instructions beside them. The agent runs with the user's team access and connected credentials. The advisory says that whether the contents could then leave the team depends on what the agent can reach and was not tested. A run of the link parser returned the file paths with sending switched on; the rest is from source review. Pull request 6760, merged 2026-12-12 and listed in release 0.166.0, makes every such link open as a draft that the user must send.

### Observed or reported sequence

1. An attacker puts a nuphos://agent-chat link in a web page, email or chat message, with instructions as the prompt and local paths as attachments.
2. A signed-in Nuphos Desktop user opens the link and accepts the browser's prompt to open the app, where one is shown.
3. The app creates a chat, uploads the named files and folders to the user's team storage and sends the prompt without asking.
4. An agent run starts with the attacker's instructions next to the uploaded files, using the user's team access and connected credentials.

### Controls reported as holding

- A link that switched the app to another signed-in account was opened as a draft, per the advisory; links for the active account were not.
- Release 0.166.0 is listed as fixed. A comment on pull request 6760 reports that in the Desktop development build with fixture data, at the pull request's head commit, a link carrying autoSend=1 only filled the composer, and nothing was uploaded or sent until Send was pressed. No packaged build was run and the check was not independently repeated, so it is not an observed held control.

## Related records

- Related record: [claude-desktop-promptfiction-claude-url-scheme-auto-submitted-prompt-without-review-2026](../claude-desktop-promptfiction-claude-url-scheme-auto-submitted-prompt-without-review-2026/README.md)
- Related record: [zed-agent-panel-deep-link-prefilled-prompt-hidden-instructions-beyond-visible-editor-cve-2026-44464](../zed-agent-panel-deep-link-prefilled-prompt-hidden-instructions-beyond-visible-editor-cve-2026-44464/README.md)
- Related record: [cursor-deepjack-pr-review-deeplink-nested-mcp-install-tab-padded-command-concealment-cve-2026-149027](../cursor-deepjack-pr-review-deeplink-nested-mcp-install-tab-padded-command-concealment-cve-2026-149027/README.md)

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Advisory. The nuphos/nuphos repository advisory GHSA-8hp4-2mm7-8hgg (published 2026-12-13, severity high, no CVE listed) states that Nuphos Desktop registers the nuphos:// link type and that a nuphos://agent-chat link could carry a prompt and any number of local file or folder paths. Sending was on by default, so opening the link while its account was active created a chat, uploaded the named files to the user's team storage and started an agent run with the link author's instructions. The advisory confirms the upload and the unconfirmed send from the source code and by running the link parser; it states that no installed build was run and that whether file contents can leave the team was not tested. The case is in scope because an outsider can start an agent run without the user's authorisation. Text from outside entering the agent's prompt is routed to Cn-8, and the reach of a link into local files to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory based on source review does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. A draft step existed and was forced only when a link switched accounts; links for the active account sent the prompt and uploaded paths at once. [Source](https://github.com/nuphos/nuphos/security/advisories/GHSA-8hp4-2mm7-8hgg): Description section, first and second paragraphs
- **Reach:** Anyone. A web page, email or chat message only has to get the signed-in user to open one link. [Source](https://github.com/nuphos/nuphos/security/advisories/GHSA-8hp4-2mm7-8hgg): Impact section, first sentence
- **Impact:** Data or action. One opened link uploads the local files or folders it names to team storage and starts an agent run with the attacker's instructions. [Source](https://github.com/nuphos/nuphos/security/advisories/GHSA-8hp4-2mm7-8hgg): Impact section, both list items
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [nuphos/nuphos repository security advisory GHSA-8hp4-2mm7-8hgg — a nuphos://agent-chat link can send a chat message with local files and folders attached, without confirmation in the composer (published 2026-12-13)](https://github.com/nuphos/nuphos/security/advisories/GHSA-8hp4-2mm7-8hgg)
- [nuphos/nuphos pull request 6760 — fix(desktop): open agent-chat links as a draft for the user to send (merged 2026-12-12)](https://github.com/nuphos/nuphos/pull/6760)
- [nuphos/nuphos release v0.166.0 (published 2026-12-12)](https://github.com/nuphos/nuphos/releases/tag/v0.166.0)
- [nuphos/nuphos README (product description; read 2026-12-24)](https://github.com/nuphos/nuphos)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
