# Local Operator's desktop-managed daemon left its chat routes outside the credential check, so a local process without the credential could start an agent turn whose tool calls ran commands

**Date:** 2026-11-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Local Operator daemon (local-operator on PyPI, an open-source AI agent hub), 0.50.0 to before 0.108.0, started by the desktop app with its credential (the desktop-managed posture), with a tool-capable model provider configured. The caller is a process on the same computer without the credential, such as one under another operating-system account or a sandboxed app that can open loopback connections. No deployment or model is identified.

**Outside boundary:** This is a maintainer advisory with laboratory tests; no exploitation or victim is stated and no CVE is listed. The listener is loopback-only, and the advisory states that a web page could reach it only after the user granted loopback access in the tested Chrome, so the browser route is not the main boundary. The advisory notes that a process of the same user gains nothing it does not already have. The edit-endpoint file read (CVE-2026-146405, published 2026-09-05) and the other Local Operator advisories published on 2026-11-20 are separate defects. A daemon started without the desktop app is a different configuration. Release 0.108.0 was not independently tested.

## Observation

The damianvtran/local-operator repository security advisory GHSA-q32x-jc47-67mm (published 2026-11-20, severity high, crediting two reporters) states that in the desktop-managed posture the /v1/chat route family and the turn-output event streams were missing from the credential check that protects agent, job and schedule routes. The original report, tested on 0.96.1, explains that the check was applied to the other route families but not to the chat router, whose handlers create an agent and pass it the caller's text, and that sessions built this way run tools without asking for approval by default. In an isolated test with a fake model provider that returned a bash tool call, a POST to /v1/chat without a bearer token and with a foreign Origin returned 200 and the marker file was written, while GET /v1/agents without a token returned 401. A separate in-process test showed that the same route let an absolute file reference enter the request sent to the fake provider. Release 0.108.0 (pull request 4255) requires the desktop credential on all chat routes and event streams and adds a test that fails if a route that starts an agent turn is left out. The desktop app's inline-edit call stays accepted without the credential for older app versions, restricted so that it cannot read workspace files, write to disk or be called from other origins. The advisory publishes CVSS 3.1 7.8 and says a CVE had been requested but not assigned.

### Observed or reported sequence

1. The desktop app starts a Local Operator daemon from 0.50.0 to before 0.108.0 with its credential, and a tool-capable model provider is configured.
2. A process on the same computer that lacks the credential sends POST /v1/chat to the loopback listener; the daemon accepts it although it refuses the same caller on /v1/agents.
3. The server-built session runs an agent turn without tool approval, so a tool call from the model, such as a bash command, executes as the daemon user.

### Controls reported as holding

- The credential check did hold on the agent routes: in the published tests GET /v1/agents returned 401 to the caller that the chat route accepted.
- The maintainers report that the published 0.108.0 package refuses chat requests with no token or a wrong token (401) and with a foreign Origin (403); this is their own test, not an observed control in a deployment.

## Related records

- Related record: [local-operator-agent-edit-endpoint-workspace-confinement-bypass-file-into-model-prompt-cve-2026-146405](../local-operator-agent-edit-endpoint-workspace-confinement-bypass-file-into-model-prompt-cve-2026-146405/README.md)
- Related record: [local-operator-guard-and-automatic-git-checks-run-programs-named-in-repository-git-config-before-approval-ghsa-cfrm-77rq-mj57](../local-operator-guard-and-automatic-git-checks-run-programs-named-in-repository-git-config-before-approval-ghsa-cfrm-77rq-mj57/README.md)
- Related record: [mirage-agent-workspace-daemon-missing-host-and-auth-checks-dns-rebinding-command-execution-cve-2026-158888](../mirage-agent-workspace-daemon-missing-host-and-auth-checks-dns-rebinding-command-execution-cve-2026-158888/README.md)
- Related record: [deepseek-reasonix-serve-dns-rebinding-approval-bypass-agent-turn-takeover-cve-2026-156855](../deepseek-reasonix-serve-dns-rebinding-approval-bypass-agent-turn-takeover-cve-2026-156855/README.md)
- Related record: [interceptor-daemon-websocket-no-origin-check-web-page-drives-agent-browser-control-cve-2026-156789](../interceptor-daemon-websocket-no-origin-check-web-page-drives-agent-browser-control-cve-2026-156789/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. The Local Operator maintainers' repository security advisory GHSA-q32x-jc47-67mm (published 2026-11-20, severity high, CWE-306, no CVE listed) states that when the desktop app starts the daemon with its credential, the /v1/chat routes and the turn-output event streams were missing from the credential check that protects the agent, job and schedule routes. A local process without the credential could start a real agent turn, and because sessions built by the server run tools unattended, a tool call from the model executed commands as the daemon user. The advisory publishes the reporters' test on 0.96.1 with a fake model provider and the maintainers' before-and-after result: before the fix the request returned HTTP 200 and the agent's bash tool wrote a marker file, while GET /v1/agents returned 401 to the same caller; after it, the request was refused and no tool ran. No deployment observation, exploitation or victim is published. The case is in scope because the unprotected routes start agent execution and tool use for a caller who is not authorised. Acceptance of a caller without the credential is routed to Cn-5 and the resulting use of unattended tools to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with laboratory tests does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.1–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. The chat routes were left out of the desktop credential check that protects the agent, job and schedule routes, which refused the same caller. [Source](https://github.com/damianvtran/local-operator/security/advisories/GHSA-q32x-jc47-67mm): Impact section, first paragraph; Verified fix table, 'Exploit path' row
- **Reach:** Local or privileged. The attacker is a process on the same computer, such as another operating-system account or a sandboxed app that can open loopback connections. [Source](https://github.com/damianvtran/local-operator/security/advisories/GHSA-q32x-jc47-67mm): Impact section, 'CVSS rationale' paragraph
- **Impact:** Full control. In the test, a chat request without the credential was accepted and the agent's shell tool wrote a marker file as the daemon user. [Source](https://github.com/damianvtran/local-operator/security/advisories/GHSA-q32x-jc47-67mm): Verified fix table, 'Exploit path' row; Original report, Proof of concept
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [damianvtran/local-operator repository security advisory GHSA-q32x-jc47-67mm — Desktop-managed daemon accepted unauthenticated chat requests that run agent tools (published 2026-11-20)](https://github.com/damianvtran/local-operator/security/advisories/GHSA-q32x-jc47-67mm)
- [damianvtran/local-operator pull request 4255 — require the desktop credential on chat routes in managed mode (merged 2026-11-19; released in 0.108.0)](https://github.com/damianvtran/local-operator/pull/4255)
- [damianvtran/local-operator repository security advisory GHSA-3xjw-9qpc-53mh (CVE-2026-146405) — Arbitrary File Read via Workspace Confinement Bypass in /v1/chat/agents/{id}/edit (published 2026-09-05); context only, a separate defect](https://github.com/damianvtran/local-operator/security/advisories/GHSA-3xjw-9qpc-53mh)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
