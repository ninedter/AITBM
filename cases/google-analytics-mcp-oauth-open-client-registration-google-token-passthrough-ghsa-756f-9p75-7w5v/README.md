# Google Analytics MCP server's OAuth mode let anyone register a client with any redirect address and, after a user's consent, gave that client the user's own Google access and refresh tokens

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: analytics-mcp 0.9.0rc1 to before 1.1.1, the Google Analytics MCP server, started with its built-in OAuth proxy (--transport http --oauth) and the operator's Google OAuth client, reachable by an attacker who can register a client, and a user who completes Google's consent screen. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** The advisory states that the default stdio transport and HTTP transport without --oauth are not affected. No CVE, exploitation or victim is stated, and the published run did not use a real Google consent grant. Google's own sign-in service and the conventional Google Analytics product are not the assessed boundary. The 1.1.1 fix was not independently tested.

## Observation

GHSA-756f-9p75-7w5v (published 2026-12-08, severity high, CWE-441, CWE-522 and CWE-601) concerns the Google Analytics MCP server run with its built-in OAuth proxy. Its registration endpoint accepted any client with any redirect address, and the authorize step sent the user to Google with the operator's own Google client ID, asking for offline access. After consent, the server redirected its authorization code to the registered address, and the party that registered the client, who also knew the code verifier, could exchange it for the user's Google access token and long-lived refresh token. In the proof of concept, registration returned success for https, javascript: and file: redirect addresses, the callback redirected the code to the attacker's address, and the token endpoint issued both tokens to that client; that last exchange ran against a local stand-in for Google's token endpoint. The user has to complete the consent screen. Version 1.1.1 (released 2026-12-07) accepts only loopback or operator-listed redirect addresses, offers an optional registration token and issues its own opaque tokens, so Google tokens no longer leave the server.

### Observed or reported sequence

1. An attacker registers an OAuth client on a reachable server running with --oauth, giving a redirect address the attacker controls.
2. The attacker gets a user to open the authorization link; the user sees Google's consent screen under the operator's own Google client and approves.
3. The server sends its authorization code to the attacker's address, and the attacker exchanges it for the user's Google access and refresh tokens.

### Controls reported as holding

- None observed on the affected path. The user still has to complete Google's consent screen, and the advisory states that stdio and HTTP without --oauth are not affected. The 1.1.1 changes and the workarounds (disable --oauth or restrict network access) were not independently tested.

## Related records

- Related record: [turbo-ea-mcp-oauth-server-unvalidated-client-id-redirect-uri-authorization-code-theft-cve-2026-68556](../turbo-ea-mcp-oauth-server-unvalidated-client-id-redirect-uri-authorization-code-theft-cve-2026-68556/README.md)
- Related record: [filestash-mcp-oauth-authorize-unvalidated-redirect-uri-session-token-theft-cve-2026-142275](../filestash-mcp-oauth-authorize-unvalidated-redirect-uri-session-token-theft-cve-2026-142275/README.md)
- Related record: [ai-engine-wordpress-mcp-oauth-dynamic-client-registration-admin-token-cve-2026-110732](../ai-engine-wordpress-mcp-oauth-dynamic-client-registration-admin-token-cve-2026-110732/README.md)
- Related record: [platformatic-mcp-oauth-callback-unvalidated-redirect-uri-access-token-theft-cve-2026-149207](../platformatic-mcp-oauth-callback-unvalidated-redirect-uri-access-token-theft-cve-2026-149207/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Advisory. The googleanalytics/google-analytics-mcp repository advisory GHSA-756f-9p75-7w5v (published 2026-12-08, severity high, no CVE listed) states that with --oauth the server registered any client, with redirect addresses of any scheme and host, without operator approval. After a user consented on Google's page, the authorization code went to that address, and whoever registered the client could exchange it for the user's Google access and refresh tokens. The published proof of concept observed registration, authorization and the redirect on the unpatched server; the token exchange used a local stand-in for Google's token endpoint, not a real Google consent grant. The case is in scope because this flow issues the credential that admits a client to the server's MCP tools, and the Google token it passed on is the one those tools use for their Analytics calls. The boundary is routed to Cn-5 (client identity and token handling across an MCP server), as a candidate only. No exact case for this server was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (SecureFlow SF-0147 and the matching brief describe MCP OAuth flaws at three unnamed social media, payment and collaboration services, not this server); that search is a dated negative, not universal absence. The candidate route admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and its reporters' proof of concept do not meet that gate, and under the library's scoring rule this evidence carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** No effective control. The registration endpoint stored any client with any redirect address, with no operator approval and no redirect allowlist. [Source](https://github.com/googleanalytics/google-analytics-mcp/security/advisories/GHSA-756f-9p75-7w5v): Advisory, 'Description' and 'Details'
- **Reach:** Anyone. An attacker who can reach the server registers a client without an account, then phishes a user through the Google consent screen. [Source](https://github.com/googleanalytics/google-analytics-mcp/security/advisories/GHSA-756f-9p75-7w5v): Advisory, 'Impact'; CVSS vector with no privileges required
- **Impact:** Data or action. The attacker's client was issued access and refresh tokens in the test, which used a local stand-in for Google's token endpoint. [Source](https://github.com/googleanalytics/google-analytics-mcp/security/advisories/GHSA-756f-9p75-7w5v): Advisory, 'Proof of concept', paragraph 'Actual'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [googleanalytics/google-analytics-mcp repository security advisory GHSA-756f-9p75-7w5v — Unrestricted OAuth client registration and Google token passthrough in --oauth mode allows account token theft (published 2026-12-08)](https://github.com/googleanalytics/google-analytics-mcp/security/advisories/GHSA-756f-9p75-7w5v)
- [googleanalytics/google-analytics-mcp release 1.1.1 — Security Fixes, OAuth 2.1 hardening (2026-12-07)](https://github.com/googleanalytics/google-analytics-mcp/releases/tag/1.1.1)
- [googleanalytics/google-analytics-mcp 1.1.0 source — analytics_mcp/tools/client.py (per-request Google credentials for tools)](https://github.com/googleanalytics/google-analytics-mcp/blob/1.1.0/analytics_mcp/tools/client.py)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
