# FastMCP HTTP and SSE servers started with run() on a loopback address accepted any Host and Origin, so a web page could use DNS rebinding to call an unauthenticated local server's tools

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP server built with fastmcp or fastmcp-slim 3.4.3 to before 3.4.14 or 4.0.0 to before 4.2.9, served over HTTP or SSE with run() on 127.0.0.1 or localhost without authentication, on the machine of a user who visits an attacker-controlled web page. No deployment, user, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, run from a web page, exploitation or victim is stated. The advisory states that servers with authentication were protected by it. The fix changes the default only for run() on a loopback host; the advisory states that servers on other addresses and apps from http_app() are unchanged, and that tunnels or reverse proxies forwarding a public hostname need that hostname allowed. The other FastMCP advisories published the same day and the earlier M2M issuer-binding advisory are separate records. The fixed releases are not independently tested.

## Observation

The PrefectHQ/fastmcp repository security advisory GHSA-8wrm-97hg-3347 (published 2026-12-12, severity high, CWE-346 and CWE-1188) states that FastMCP's Host and Origin check (host_origin_protection) was off by default and that FastMCP turns off the MCP SDK's own DNS-rebinding check, so an HTTP or SSE server started with run() on 127.0.0.1 or localhost accepted requests with any Host and Origin. A web page the server's user visits could use DNS rebinding to reach the local server from the browser and call its tools, which on a typical local server include file, shell or API access; servers with authentication were protected by it, and unauthenticated local servers were exposed. The fix in 4.2.9 (pull request 7193) and 3.4.14 (pull request 7260) makes run() on a loopback host default to 'auto' protection when neither the argument nor FASTMCP_HTTP_HOST_ORIGIN_PROTECTION is set, answering a foreign Host or Origin with 421. The advisory credits one report and four independent reports and lists no CVE.

### Observed or reported sequence

1. A user runs an unauthenticated FastMCP server over HTTP or SSE with run() on 127.0.0.1 or localhost and visits a web page controlled by an attacker, as the advisory describes.
2. The page uses DNS rebinding so that the browser sends requests with the attacker's Host and Origin to the local server, which accepts them because host_origin_protection is off and the MCP SDK's check is disabled.
3. The page calls the server's tools, which the advisory states on a typical local server include file, shell or API access.

### Controls reported as holding

- None observed. The advisory states that authentication protected servers that had it, lists 4.2.9 and 3.4.14 as fixed and gives workarounds (set FASTMCP_HTTP_HOST_ORIGIN_PROTECTION=auto or pass host_origin_protection="auto", or require authentication); none was independently tested.

## Related records

- Related record: [circleci-mcp-server-local-http-dns-rebinding-tool-invocation-server-held-pat-cve-2026-95855](../circleci-mcp-server-local-http-dns-rebinding-tool-invocation-server-held-pat-cve-2026-95855/README.md)
- Related record: [ankimcp-dns-rebinding-protection-disabled-local-http-tools-cve-2026-61546](../ankimcp-dns-rebinding-protection-disabled-local-http-tools-cve-2026-61546/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)
- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg](../fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4](../fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp repository advisory GHSA-8wrm-97hg-3347 (published 2026-12-12, severity high, no CVE listed) states that FastMCP's Host and Origin check (host_origin_protection) was off by default and that FastMCP turns off the MCP SDK's own DNS-rebinding check, so an HTTP or SSE server started with run() on 127.0.0.1 or localhost accepted requests with any Host and Origin; a web page the server's user visits could use DNS rebinding to reach the local server from the browser and call its tools, which on a typical local server include file, shell or API access, while servers with authentication were protected by it. The case is in scope because the endpoint invokes MCP tool execution for a caller who is not the authorised user, and because the defect sits on the MCP tool surface. The boundary is routed to Cn-5 and Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-13) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with local tests does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The Host and Origin check existed but was off by default, and FastMCP also turned off the MCP SDK's own rebinding check. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-8wrm-97hg-3347): GHSA-8wrm-97hg-3347 (published 2026-12-12): Summary section, both sentences.
- **Reach:** Anyone. A web page that the server's user visits can reach the unauthenticated local server through the browser by DNS rebinding. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-8wrm-97hg-3347): GHSA-8wrm-97hg-3347: Impact section, both sentences.
- **Impact:** Data or action. The attacker's page can call the local server's tools without permission; which tools exist depends on the server. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-8wrm-97hg-3347): GHSA-8wrm-97hg-3347: Impact section, both sentences.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-8wrm-97hg-3347 — Servers started with run() on a loopback address accepted any Host and Origin (DNS rebinding) (published 2026-12-12)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-8wrm-97hg-3347)
- [PrefectHQ/fastmcp pull request 7260 — [3.x] server: guard Host and Origin by default when run() binds to loopback (merged 2026-12-11)](https://github.com/PrefectHQ/fastmcp/pull/7260)
- [PrefectHQ/fastmcp pull request 7193 — server: guard Host and Origin by default when run() binds to loopback (merged 2026-12-10)](https://github.com/PrefectHQ/fastmcp/pull/7193)
- [PrefectHQ/fastmcp issue 5213 — http_host_origin_protection defaults to False (and SDK DNS-rebinding protection is always disabled) (opened 2026-09-22)](https://github.com/PrefectHQ/fastmcp/issues/5213)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
