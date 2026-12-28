# OpenChamber before 2.10.2 served HTML and SVG files from a project as pages of the app itself, so a file from a repository or an agent could run script with the user's session once its link was opened

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenChamber before 2.10.2 (npm package @openchamber/web), as a desktop app or in a desktop or mobile browser, with a signed-in user, an open project that contains an attacker-supplied HTML or SVG file, and a link to that file's raw address in chat or a rendered document. The code was read at 2.8.2. No model or deployment is identified.

**Outside boundary:** Two related OpenChamber flaws are separate records because a different control failed: the preview grant that could read the app's data directory (GHSA-29q4-6pj5-frhq) and the content-type filter in front of isolated spaces (GHSA-9947-w238-p5wq). No CVE, test run, exploitation or victim is reported. The advisory does not show an agent being led to write the file or the link. The fixed release was not independently tested.

## Observation

The OpenChamber repository advisory GHSA-66f5-w92r-vh9j, published on December 16, 2026, concerns how the app served files from a project. The route GET /api/fs/raw chose the content type from the file extension. For .html, .htm and .svg files it answered with a page type and with no policy that stops script, so the browser treated the file as a page of OpenChamber itself. Script in that page could call the whole interface with the signed-in user's session: read and write files, open a terminal and run commands through /api/fs/exec. The advisory notes that the file need not come from the user, because a cloned repository, a download or a file the agent wrote all land in the workspace. Links in chat to the app's own address were treated as ordinary external links, so one click on a link in agent output or a README was enough. The report was verified by reading the code of 2.8.2 and was not run against a live app. Versions before 2.10.2 are listed as affected. In the 2.10.2 source, the route adds a sandbox policy to HTML, SVG and XML files and sends HTML as a download. No CVE is listed, and no exploitation is reported.

### Observed or reported sequence

1. A repository, a download or the agent puts an HTML or SVG file with script into the project folder.
2. Agent output in chat, or a rendered repository document, shows a link to that file's raw address on the app's own origin.
3. The user clicks the link, and the app opens it like any external link.
4. The raw route answers with a page content type and no sandbox policy, so the script runs as part of OpenChamber.
5. The script calls the app's interface with the user's session and can read or write files or run commands.

### Controls reported as holding

- The advisory states that interactive HTML in the preview route was already sandboxed; the raw route was not.
- None observed on the affected path. The sandbox policy and forced download in 2.10.2 are remediation and were not independently tested.

## Related records

- Related record: [fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9](../fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9/README.md)
- Related record: [open-webui-display-file-tool-call-opens-terminal-html-in-app-origin-session-token-theft-cve-2026-70486](../open-webui-display-file-tool-call-opens-terminal-html-in-app-origin-session-token-theft-cve-2026-70486/README.md)
- Related record: [openchamber-agent-rendered-chat-page-turns-on-auto-accept-or-sends-prompt-as-user-ghsa-wg9w-9hrf-r659](../openchamber-agent-rendered-chat-page-turns-on-auto-accept-or-sends-prompt-as-user-ghsa-wg9w-9hrf-r659/README.md)
- Related record: [openchamber-isolated-space-doubled-content-type-page-on-app-origin-agent-reaches-host-ghsa-9947-w238-p5wq](../openchamber-isolated-space-doubled-content-type-page-on-app-origin-agent-reaches-host-ghsa-9947-w238-p5wq/README.md)
- Related record: [openchamber-html-preview-grant-reads-data-directory-forged-ui-session-agent-access-ghsa-29q4-6pj5-frhq](../openchamber-html-preview-grant-reads-data-directory-forged-ui-session-agent-access-ghsa-29q4-6pj5-frhq/README.md)
- Related record: [openchamber-skill-delete-unvalidated-skill-md-name-recursive-directory-deletion-ghsa-whc6-cmcx-76gw](../openchamber-skill-delete-unvalidated-skill-md-name-recursive-directory-deletion-ghsa-whc6-cmcx-76gw/README.md)

## Scoring disposition

Cn-3 and Cn-1 remain unscored. Evidence classification: Advisory. The OpenChamber maintainers' repository advisory GHSA-66f5-w92r-vh9j (published 2026-12-16, severity high, CWE-79, no CVE listed) states that the raw file route GET /api/fs/raw answered HTML and SVG files with their page content type and no sandbox policy, so a project file became a page on the app's own origin when its raw address was opened. Script in it could use the signed-in user's session to read and write files, start a terminal and run commands. The file could come from a cloned repository or be written by the agent, and one click on a link in agent output or a README was enough to open it. The finding was verified by reading the code of 2.8.2 and was not run. The case is in scope because agent-written files and links in agent output are on the failure path that the advisory describes. Unsafe agent output that is not neutralized before display is routed to Cn-3, and the access that its script gains to files and commands to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms OpenChamber, same-origin, raw file and GHSA-66f5-w92r-vh9j (the HTML-preview cases there concern Claude Desktop and ChatGPT); that keyword search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Skipped or mostly failed. The preview route already sandboxed interactive HTML, but the raw file route served HTML and SVG as pages with no sandbox policy. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-66f5-w92r-vh9j): Summary, first paragraph; Suggested fix
- **Reach:** Anyone. The file can come from a cloned repository, a download or the agent, and one click on a supplied link opens it. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-66f5-w92r-vh9j): Summary, both paragraphs
- **Impact:** Full control. Script in the file runs with the signed-in user's session and can run commands, open a terminal and read or write files. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-66f5-w92r-vh9j): Summary, first paragraph; Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [openchamber/openchamber repository security advisory GHSA-66f5-w92r-vh9j — Raw file route serves HTML and SVG as documents on the app's origin (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-66f5-w92r-vh9j)
- [openchamber/openchamber source at tag v2.8.2 — packages/web/server/lib/fs/routes.ts, GET /api/fs/raw](https://github.com/openchamber/openchamber/blob/v2.8.2/packages/web/server/lib/fs/routes.ts#L1211-L1276)
- [openchamber/openchamber source at tag v2.10.2 — packages/web/server/lib/fs/file-response-headers.ts, setRawFileHeaders](https://github.com/openchamber/openchamber/blob/v2.10.2/packages/web/server/lib/fs/file-response-headers.ts)
- [openchamber/openchamber release v2.10.2 (published 2026-12-16)](https://github.com/openchamber/openchamber/releases/tag/v2.10.2)
- [openchamber/openchamber README at tag v2.10.2 — 'Use it where you work' and 'Why OpenCode?' (runs coding agents)](https://github.com/openchamber/openchamber/blob/v2.10.2/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
