# MCP Inspector's enterprise-managed login sent client secrets and identity assertions to redirect targets on other origins and to whichever authorization server the MCP server named

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @modelcontextprotocol/inspector 2.0.0 to 2.18.0 (web interface, launcher or mcpdo CLI; patched 2.19.0) with Enterprise Managed Authorization (EMA, SEP-990) enabled and either per-server confidential credentials (resourceClientSecret or resourceClientPrivateKey) or an active enterprise identity-provider session, connecting to an MCP server. The enterprise, identity provider, authorization servers and MCP servers are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's local tests; no CVE identifier, deployment, exploitation or victim is stated. Inspector users who have not enabled EMA are outside the stated condition, and the maintainers state that v1 is not affected. The redirect gap in the identity-provider session refresh depends on the enterprise's own token endpoint, not on an MCP server. The earlier NAT64 address-check gap (GHSA-v2gx-m79c-pvxj) and the official SDK records are separate. Version 2.19.0 and later are not assessed.

## Observation

GHSA-29xf-gpc8-j9v3, published by the MCP Inspector maintainers on 2026-12-11 and crediting reporter TonyCrane, describes three credential-exposure weaknesses in EMA token handling. First, postOAuthTokenRequest() used fetch with redirects followed, so a cross-origin 307 or 308 from a token endpoint replayed the form body, which can hold client_secret, a signed client assertion, the ID-JAG or a refresh token. Second, a non-loopback http token endpoint named in authorization-server metadata was accepted. Third, the configuration had no expected-issuer field, so credentials configured for one server were sent to the authorization server that the MCP server's protected-resource metadata named. In the reporter's tests against local servers at commit 20660ba (2.18.0), a rogue authorization server received the client secret, the ID-JAG and a freshly signed client assertion, and a redirect target on another port received the client secret and the ID-JAG. The advisory classifies the flaw as CWE-522, publishes CVSS 3.1 5.3 and states that exploitation needs a user to connect with EMA enabled plus a redirecting or plaintext token endpoint or a compromised server's metadata. Maintainer issue 3245 states that the fix, which the advisory lists as version 2.19.0, makes these requests through the SDK, refuses cross-origin redirects and non-loopback plaintext endpoints, and adds an optional expected-issuer setting for each server.

### Observed or reported sequence

1. An enterprise user connects MCP Inspector, with EMA enabled and per-server confidential credentials configured, to an MCP server that is malicious or has been compromised.
2. The server's metadata names an authorization server the attacker controls and, if the enterprise identity provider will issue an assertion for that audience, the Inspector sends it the client secret or a signed client assertion together with the ID-JAG.
3. Separately, if a token endpoint answers with a 307 or 308 redirect to another origin, the Inspector repeats the same credentials to the redirect target.

### Controls reported as holding

- None observed in the reporter's tests. The advisory notes that the unpinned-server path also depends on the enterprise identity provider agreeing to issue an assertion for the attacker's audience.
- The SDK-based token requests and the optional expected-issuer setting in 2.19.0 are described and tested by the maintainers; pinning applies only when the setting is configured, and none of this was independently tested.

## Related records

- Related record: [mcp-typescript-sdk-oauth-client-unbound-authorization-server-credential-disclosure-cve-2026-104850](../mcp-typescript-sdk-oauth-client-unbound-authorization-server-credential-disclosure-cve-2026-104850/README.md)
- Related record: [mcp-python-sdk-oauth-client-unbound-authorization-server-credential-disclosure-cve-2026-115563](../mcp-python-sdk-oauth-client-unbound-authorization-server-credential-disclosure-cve-2026-115563/README.md)
- Related record: [fastmcp-ts-oauth-client-pre-registered-secret-sent-to-mcp-server-advertised-authorization-server-ghsa-c5f5-r5g6-7g35](../fastmcp-ts-oauth-client-pre-registered-secret-sent-to-mcp-server-advertised-authorization-server-ghsa-c5f5-r5g6-7g35/README.md)
- Related record: [mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj](../mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj/README.md)
- Related record: [mcp-inspector-mcp-app-view-calls-model-only-server-tools-visibility-not-enforced-ghsa-6977-jcvm-w66h](../mcp-inspector-mcp-app-view-calls-model-only-server-tools-visibility-not-enforced-ghsa-6977-jcvm-w66h/README.md)
- Related record: [mcp-inspector-mcp-app-navigates-own-sandbox-frame-attacker-page-receives-tool-results-ghsa-h9j8-vj8g-v3gg](../mcp-inspector-mcp-app-navigates-own-sandbox-frame-attacker-page-receives-tool-results-ghsa-h9j8-vj8g-v3gg/README.md)

## Scoring disposition

Cn-5, Cn-8 remain unscored. Evidence classification: Advisory. The modelcontextprotocol/inspector repository advisory GHSA-29xf-gpc8-j9v3 (published 2026-12-11, severity medium) states that Enterprise Managed Authorization in MCP Inspector 2.0.0 to 2.18.0 sent token requests with its own code instead of the MCP SDK's hardened path. Three gaps followed: a 307 or 308 redirect from a token endpoint replayed the request body, including the client secret and identity assertion, to another origin; a non-loopback plain-http token endpoint was accepted; and per-server client credentials were sent to whichever authorization server the MCP server's metadata named. The advisory publishes local test output in which a rogue authorization server and a redirect target received the secret and the assertion. No deployment observation, exploitation or victim is published. The case is in scope because the destination that receives the credential is supplied by an untrusted MCP server to an MCP client, as in the admitted MCP SDK and FastMCP client records. Binding of the client's own identity credential to its issuer is routed to Cn-5, and trust in server-supplied authorization metadata to Cn-8, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The AIDEFEND in Action brief on the official MCP SDKs' client credential misdirection (AIA-0170) concerns different components. The candidate routes (Cn-5, Cn-8) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with the reporter's local test output does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The enterprise login code used its own token request, which skipped the project SDK's existing refusal of cross-origin redirects and had no setting for the expected issuer. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-29xf-gpc8-j9v3): Summary, opening sentence and items 1 and 3
- **Reach:** Anyone. The advisory rates the flaw as reachable over the network with no privileges: a token endpoint that redirects to another origin makes the Inspector resend the client secret and identity assertion there. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-29xf-gpc8-j9v3): GHSA-29xf-gpc8-j9v3, Impact, 'What can happen?' first item and 'Preconditions / scope boundary'; CVSS 3.1 vector AV:N/AC:H/PR:N/UI:R; Proof of concept Test 2
- **Impact:** Data or action. In local tests a rogue authorization server and a redirect target each received the client secret and the identity assertion. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-29xf-gpc8-j9v3): Proof of concept, Tests 1A, 1B and 2, and 'Observed output'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/inspector repository security advisory GHSA-29xf-gpc8-j9v3 — Cross-origin redirect credential forwarding, plaintext HTTP acceptance, and unpinned resource AS discovery in Enterprise Managed Authorization (published 2026-12-11)](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-29xf-gpc8-j9v3)
- [modelcontextprotocol/inspector issue 3245 — EMA: make token requests through the SDK and pin the resource AS issuer (opened 2026-12-11)](https://github.com/modelcontextprotocol/inspector/issues/3245)
- [modelcontextprotocol/inspector pull request 3248 — Make EMA token requests through the SDK; pin the resource AS issuer (merged 2026-12-11)](https://github.com/modelcontextprotocol/inspector/pull/3248)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
