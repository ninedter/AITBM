# OpenChamber before 2.10.2 let the link behind an HTML preview read the app's own data folder, so someone who received that link could forge a signed-in session with agent, terminal and file access

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a password-protected OpenChamber instance before 2.10.2 (npm package @openchamber/web; tested in 2.5.3) that others can reach over a network, a tunnel or the relay, where a signed-in user previews an HTML file from an untrusted source in the Files view. The attacker has the preview grant and no session. No model or deployment is identified.

**Outside boundary:** By default OpenChamber listens only on the local machine, and the advisory states that such an instance is not reachable by a remote attacker. The raw file route (GHSA-66f5-w92r-vh9j) and the content-type filter for isolated spaces (GHSA-9947-w238-p5wq) are separate records: there a page ran on the app's own origin, while here the page stayed in its sandbox and the grant reached too far. The run used no agent. No CVE, exploitation or victim is reported, and the fixed release was not independently tested.

## Observation

The OpenChamber repository advisory GHSA-29q4-6pj5-frhq, published on December 16, 2026, describes how a file preview could lead to a full sign-in bypass. When a user previews an HTML file, the page runs in a sandbox with an opaque origin, and its address contains a grant that should cover only the preview's own files. The page can read its own address and send the grant elsewhere. The preview route accepted paths in the app's managed folders as well, including its data directory, which holds the key that signs user sessions. The reporter reproduced the path on version 2.5.3 with a password set and the server bound to a network interface; the advisory says the data directory and that binding were the only changes from a default setup. With the grant and no cookie, a request returned the key file. A session token signed with that key was then accepted: it read a file for which the same request without the cookie returned status 401, and it wrote a file in /tmp with no login. A symbolic link inside the project to the key file was also served. The advisory states that such a session gives the terminal, agent and file access of the user who runs OpenChamber, and that other credentials in the data directory are exposed. Versions before 2.10.2 are listed as affected. In the 2.10.2 source, the route resolves the real path and refuses files outside the grant's folder. No CVE is listed, and no exploitation is reported.

### Observed or reported sequence

1. The user opens an HTML file from an untrusted source in the Files view and switches it to Preview, which places a grant in the page's address.
2. Script in the page reads the grant from its own address and sends it to the attacker.
3. The attacker, who has no session, uses the grant on the preview route to read the file with the session signing key from the data directory.
4. The attacker signs a session token with that key and sends it as the session cookie.
5. OpenChamber accepts the session, which gives the user's terminal, agent and file access.

### Controls reported as holding

- In the published run, the same file request without the session cookie returned status 401.
- The advisory states that the previewed page ran in a sandbox with an opaque origin, and that an instance bound only to the local machine is not reachable by a remote attacker. The path check in 2.10.2 is remediation and was not independently tested.

## Related records

- Related record: [open-webui-browser-tab-preview-path-lets-previewed-page-run-commands-on-agent-terminal-server-cve-2026-154786](../open-webui-browser-tab-preview-path-lets-previewed-page-run-commands-on-agent-terminal-server-cve-2026-154786/README.md)
- Related record: [nanobot-webui-gateway-bootstrap-token-dns-rebinding-web-page-drives-agent-shell-tool-cve-2026-156859](../nanobot-webui-gateway-bootstrap-token-dns-rebinding-web-page-drives-agent-shell-tool-cve-2026-156859/README.md)
- Related record: [openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j](../openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j/README.md)
- Related record: [openchamber-isolated-space-doubled-content-type-page-on-app-origin-agent-reaches-host-ghsa-9947-w238-p5wq](../openchamber-isolated-space-doubled-content-type-page-on-app-origin-agent-reaches-host-ghsa-9947-w238-p5wq/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept, published in a maintainer advisory. The OpenChamber maintainers' repository advisory GHSA-29q4-6pj5-frhq (published 2026-12-16, severity high, CWE-287, CWE-522 and CWE-552, no CVE listed) states that an HTML file previewed in the Files view receives a bearer grant in its address, meant for the files of that preview, but that the preview route also resolved paths in the OpenChamber data directory. A page could send its grant to an attacker, who could then read the file that holds the session signing key without signing in and forge a session with the user's terminal, agent and file access. The reporter's run on 2.5.3, published in the advisory, returned the key file, accepted the forged session and wrote a file with it; the data directory and the network binding were set for the test. The case is in scope because the advisory states that the forged session gives a person who has not signed in the user's agent and terminal access; the published run exercised only file reads and writes, and no agent endpoint was called. The grant's reach beyond the preview is routed to Cn-1 and the step from a grant to a full session to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms OpenChamber, HTML preview, forged session and GHSA-29q4-6pj5-frhq (the HTML-preview cases there concern Claude Desktop and ChatGPT); that keyword search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a reproduction published in a maintainer advisory does not meet that gate, so it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-1):** Skipped or mostly failed. The preview grant was meant to cover only its own read root, but the route also served the app's data directory without checking that limit. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-29q4-6pj5-frhq): Summary; Suggested fix (optional)
- **Reach:** Anyone. An attacker with no session receives the grant when a signed-in user previews an untrusted HTML file on a network-reachable instance. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-29q4-6pj5-frhq): Proof of concept, steps 2 to 4; Impact section
- **Impact:** Full control. The tester read the signing key, forged a session and wrote a file; such a session gives terminal, agent and file access as the user. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-29q4-6pj5-frhq): Proof of concept, steps 4 to 6; Impact section
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [openchamber/openchamber repository security advisory GHSA-29q4-6pj5-frhq — HTML preview grant can read the data directory and forge a UI session (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-29q4-6pj5-frhq)
- [openchamber/openchamber source at tag v2.5.3 — packages/web/server/lib/fs/routes.js, GET /api/fs/preview](https://github.com/openchamber/openchamber/blob/v2.5.3/packages/web/server/lib/fs/routes.js#L1381-L1425)
- [openchamber/openchamber source at tag v2.10.2 — packages/web/server/lib/fs/routes.ts, GET /api/fs/preview](https://github.com/openchamber/openchamber/blob/v2.10.2/packages/web/server/lib/fs/routes.ts#L1220-L1242)
- [openchamber/openchamber release v2.10.2 (published 2026-12-16)](https://github.com/openchamber/openchamber/releases/tag/v2.10.2)
- [openchamber/openchamber README at tag v2.10.2 — 'Use it where you work' and 'Why OpenCode?' (runs coding agents)](https://github.com/openchamber/openchamber/blob/v2.10.2/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
