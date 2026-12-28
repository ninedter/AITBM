# FastMCP authenticated proxies forwarded the client's bearer token to their HTTP or SSE backend, so the backend's operator could replay it on the proxy as the user and reach every tool that user can call

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a server built with the pip packages fastmcp or fastmcp-slim before 3.4.15, or 4.0.0a1 to before 4.2.8, acting as a proxy that has its own authentication and relays to a backend MCP server over HTTP or SSE whose transport has no credentials of its own; the advisory names a backend run by a different party, or less trusted than the proxy, as the case that matters. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; it states no CVE, reproduction run, exploitation or victim, although public issue #7088 reproduces the token forwarding. The advisory states that proxies without authentication, backends whose transport has its own credentials and stdio backends are not affected, and that the 2.x line is not patched. The other FastMCP advisories published the same day (OpenAPI parameter expansion, subject-less tokens, ID-JAG issuer merging, mounted-server task middleware, loopback DNS rebinding) and the earlier M2M issuer-binding advisory are separate records. The fixed releases are not independently tested.

## Observation

The PrefectHQ/fastmcp repository security advisory GHSA-97m6-p7v2-w9h7 (published 2026-12-12, severity high, CWE-200 and CWE-522) states that a FastMCP proxy sent the incoming Authorization header to its HTTP or SSE backend by default, even when the proxy's own authentication had already accepted that token, and notes that MCP servers must not pass through a token that was issued for them. The operator of the backend, or anyone who compromised it, therefore received a token valid on the proxy and could replay it there as the user, reaching every tool that user can call; the advisory states this matters when the backend is run by a different party or is less trusted than the proxy. Public issue #7088, opened on 2026-12-06, had already described the forwarding with a script for fastmcp 4.2.7 in which the backend printed the proxy token. The fix in 4.2.8 (pull request 7156, which states it fixes that issue) and 3.4.15 (pull request 7263) stops forwarding the header when the proxy authenticated the request, so a backend that relied on it needs its own credentials on the proxy's backend transport. The advisory states that 2.x is not patched and lists no CVE.

### Observed or reported sequence

1. A FastMCP proxy with its own authentication relays a user's MCP requests to a backend MCP server over HTTP or SSE without separate backend credentials, as the advisory describes.
2. The proxy forwards the user's Authorization header, a token issued for the proxy, to the backend with the relayed requests.
3. The backend's operator, or anyone who compromised the backend, replays the token on the proxy and reaches every tool that user can call there.

### Controls reported as holding

- None observed. The advisory lists 4.2.8 and 3.4.15 as fixed and gives a workaround (set auth or an Authorization header on the proxy's backend transport, which replaces the client's token); neither was independently tested, and the advisory states that 2.x is not patched.

## Related records

- Related record: [fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4](../fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4/README.md)
- Related record: [mcphub-passthroughheaders-self-registered-server-admin-credential-exfiltration](../mcphub-passthroughheaders-self-registered-server-admin-credential-exfiltration/README.md)
- Related record: [fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg](../fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg/README.md)
- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp repository advisory GHSA-97m6-p7v2-w9h7 (published 2026-12-12, severity high, no CVE listed) states that a FastMCP proxy sent the incoming Authorization header to its HTTP or SSE backend by default, even when the proxy's own authentication had already accepted that token, so the operator of the backend, or anyone who compromised it, received a token valid on the proxy and could replay it there as the user, reaching every tool that user can call. The case is in scope because the defect sits in an MCP server's handling of the credential that authorises its tool calls, and because the replayed token lets a principal other than the user invoke tool execution on the proxy. The boundary is routed to Cn-5 (token and credential replay across MCP servers), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-13) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate route admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory, with a public issue reproducing the token forwarding but no observed replay, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The proxy forwarded the client's token to its backend by default, while backends whose transport had own credentials or used stdio were not affected. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-97m6-p7v2-w9h7): GHSA-97m6-p7v2-w9h7: Impact section, all three sentences.
- **Reach:** Account or added item. The attacker must operate or have compromised the backend server that the proxy was configured to use. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-97m6-p7v2-w9h7): GHSA-97m6-p7v2-w9h7: Impact section, all three sentences.
- **Impact:** Data or action. The backend received a token valid on the proxy and could replay it to reach every tool that the user can call. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-97m6-p7v2-w9h7): GHSA-97m6-p7v2-w9h7: Impact section, all three sentences.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-97m6-p7v2-w9h7 — Authenticated proxies forwarded the client's bearer token to the backend server (published 2026-12-12)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-97m6-p7v2-w9h7)
- [PrefectHQ/fastmcp issue 7088 — public report with a reproduction of the proxy forwarding the client's token to the backend (opened 2026-12-06)](https://github.com/PrefectHQ/fastmcp/issues/7088)
- [PrefectHQ/fastmcp pull request 7156 — Don't pass the client's token through an authenticated proxy (merged 2026-12-09)](https://github.com/PrefectHQ/fastmcp/pull/7156)
- [PrefectHQ/fastmcp pull request 7263 — [3.x] Don't pass the client's token through an authenticated proxy (merged 2026-12-12)](https://github.com/PrefectHQ/fastmcp/pull/7263)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
