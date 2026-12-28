# OpenChamber before 2.10.2 let an agent's isolated space answer with two content types at once, so its page could load as part of the host app and give the agent the user's access outside the container

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenChamber before 2.10.2 (npm package @openchamber/web), as a desktop app or in a browser, with isolated spaces switched on, one space running, and a signed-in user who opens an address of the form /api/spaces/\<id\>/\<route\>. The agent inside the space controls the server that answers there. The code was read at 2.9.1. No model or deployment is identified.

**Outside boundary:** The advisory mentions a second, availability-only finding about slow answers from a space and leaves it out; it is not covered here. The raw file route (GHSA-66f5-w92r-vh9j) and the preview grant (GHSA-29q4-6pj5-frhq) failed in different controls and are separate records. No CVE, full run, exploitation or victim is reported, and no agent is reported to have tried this. The fixed release was not independently tested.

## Observation

The OpenChamber repository advisory GHSA-9947-w238-p5wq, published on December 16, 2026, describes a way out of the app's isolated spaces. A space lets an agent work inside a container on a copy of the project, and the module's documentation says the host treats everything that comes out of a space as untrusted data. The host forwards the answers of the server inside the space under its own web origin. To keep a space from placing a page there, it changed page content types to plain text. The test was a list of forbidden types matched at the start of the header. A header with two types, text/plain followed by text/html, did not match and was forwarded unchanged, without a sandbox policy. The advisory reports two checks: the pattern from the 2.9.1 source did not match the doubled header, and headless Chromium 149 parsed a local server's answer with that header as HTML and ran its script. If the user opened such an address, the script would act with the user's session on the host, including files, the terminal and commands. The path was not run against a live OpenChamber. Versions before 2.10.2 are listed as affected. The 2.10.2 source keeps only listed content types and adds a sandbox policy to the answers it forwards. No CVE is listed, and no exploitation is reported.

### Observed or reported sequence

1. The user runs an agent in an isolated space; the agent controls the server that answers inside the container.
2. That server answers a forwarded request with the header 'Content-Type: text/plain, text/html' and an HTML page that contains script.
3. The host's filter sees the header start with text/plain, does not treat the answer as a page and forwards it unchanged.
4. The user opens, or is led to, that address on the app's own origin, and the browser reads the answer as HTML.
5. The script calls the host app with the user's session and can reach host files, the terminal and command execution.

### Controls reported as holding

- In the advisory's check, the filter pattern did match a plain text/html header, which the forwarder rewrites to text/plain; the doubled header was not matched.
- None observed on the affected path. The list of allowed content types and the sandbox policy in 2.10.2 are remediation and were not independently tested.

## Related records

- Related record: [deepseek-harness-loopback-control-api-sandbox-escape](../deepseek-harness-loopback-control-api-sandbox-escape/README.md)
- Related record: [open-webui-browser-tab-preview-path-lets-previewed-page-run-commands-on-agent-terminal-server-cve-2026-154786](../open-webui-browser-tab-preview-path-lets-previewed-page-run-commands-on-agent-terminal-server-cve-2026-154786/README.md)
- Related record: [openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j](../openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j/README.md)
- Related record: [openchamber-html-preview-grant-reads-data-directory-forged-ui-session-agent-access-ghsa-29q4-6pj5-frhq](../openchamber-html-preview-grant-reads-data-directory-forged-ui-session-agent-access-ghsa-29q4-6pj5-frhq/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The OpenChamber maintainers' repository advisory GHSA-9947-w238-p5wq (published 2026-12-16, severity high, CWE-79, no CVE listed) states that everything an isolated space answers is passed to the browser under the app's own origin, and that the forwarder rewrote page content types to plain text with a pattern that looked only at the start of the header. A space that answered 'text/plain, text/html' passed the pattern, while Chromium read the last type and ran the page. Script from the space would then act with the signed-in user's session on the host, including files, the terminal and command execution, so the agent inside the container could leave the boundary the space exists to provide. The pattern and the browser behaviour were measured; the full path was not run against OpenChamber. The case is in scope as an agent-action and autonomy failure, because the failed control is the container boundary around an agent. The agent's reach beyond its space is routed to Cn-1 and the gain of the user's rights to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms OpenChamber, isolated space, content type and GHSA-9947-w238-p5wq; that keyword search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with two component checks and no full run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. The forwarder tests each content type against a list of page types and catches text/html, but a header carrying two types does not match and passes unchanged. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-9947-w238-p5wq): Summary, first and second paragraphs; Proof of concept, step 6
- **Reach:** Account or added item. The attacker is the agent already running inside the isolated space, where it controls the server that answers the forwarded request. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-9947-w238-p5wq): Proof of concept, step 1
- **Impact:** Full control. Script from the space would run on the host app's origin with the user's session, giving host files, terminal and command execution; the full chain was not run. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-9947-w238-p5wq): Impact, first paragraph; Proof of concept, opening paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [openchamber/openchamber repository security advisory GHSA-9947-w238-p5wq — A content type a space chooses puts its page on the app's origin (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-9947-w238-p5wq)
- [openchamber/openchamber source at tag v2.9.1 — packages/web/server/lib/spaces/dispatcher.ts, applyResponseHeaders](https://github.com/openchamber/openchamber/blob/v2.9.1/packages/web/server/lib/spaces/dispatcher.ts#L487-L502)
- [openchamber/openchamber documentation at tag v2.9.1 — packages/web/server/lib/spaces/DOCUMENTATION.md, Spaces module](https://github.com/openchamber/openchamber/blob/v2.9.1/packages/web/server/lib/spaces/DOCUMENTATION.md)
- [openchamber/openchamber source at tag v2.10.2 — packages/web/server/lib/upstreams/forwarder.ts, applyResponseHeaders](https://github.com/openchamber/openchamber/blob/v2.10.2/packages/web/server/lib/upstreams/forwarder.ts#L274-L291)
- [openchamber/openchamber release v2.10.2 (published 2026-12-16)](https://github.com/openchamber/openchamber/releases/tag/v2.10.2)
- [openchamber/openchamber README at tag v2.10.2 — 'Use it where you work' and 'Why OpenCode?' (runs coding agents)](https://github.com/openchamber/openchamber/blob/v2.10.2/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
