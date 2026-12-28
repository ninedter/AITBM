# FastMCP for TypeScript OAuth clients sent a pre-registered client secret to whichever authorization server the MCP server advertised, so a malicious MCP server could collect it

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP client built on @prefecthq/fastmcp-ts before 1.19.0 (advisory; patched 1.19.0, with the new issuer option set) using the OAuth or BrowserOAuth provider with a pre-registered clientSecret, connecting to an MCP server that advertises an authorization server. The deployment, OAuth provider, client application and MCP servers are not identified.

**Outside boundary:** The advisory itself gives no test; pull request 7366 reports a project test; no CVE identifier, deployment, exploitation or victim is stated. Clients without a clientSecret, including dynamic client registration, are stated as not exposed. Clients on 1.19.0 without the issuer option remain exposed per the advisory and are not separately assessed. The Windows browser-launcher command injection GHSA-55mv-72ff-88r2 is a separate record.

## Observation

Advisory GHSA-c5f5-r5g6-7g35, published by the PrefectHQ/fastmcp maintainers on 2026-12-15 and crediting reporter TonyCrane, states that the OAuth and BrowserOAuth client providers in @prefecthq/fastmcp-ts accept a pre-registered clientId and clientSecret but had no way to say which authorization server they belong to, so the credentials were sent to whichever authorization server the MCP server advertised, and that whoever holds the secret can impersonate that OAuth client to the real authorization server. The advisory lists @prefecthq/fastmcp-ts before 1.19.0 as affected and 1.19.0 as patched, classifies the flaw as CWE-522 and publishes CVSS 3.1 7.4. It states that 1.19.0 (pull request 7366) adds an issuer option that makes the flow fail before any credentials are sent when the MCP server advertises a different issuer, that without it the credentials are still sent and OAuth logs a warning, and that until upgrade pre-registered secrets should be used only with trusted MCP servers and rotated if used with an untrusted one.

### Observed or reported sequence

1. An MCP client on @prefecthq/fastmcp-ts before 1.19.0 is configured with a pre-registered OAuth clientId and clientSecret and connects to an MCP server.
2. A malicious or compromised MCP server advertises an authorization server it controls.
3. The client sends the pre-registered credentials to that authorization server, whose operator can then impersonate the OAuth client to the real authorization server, per the advisory.

### Controls reported as holding

- Clients without a clientSecret, including those using dynamic client registration, do not expose one, per the advisory.
- The issuer option in 1.19.0 is described as failing the flow before credentials are sent on an issuer mismatch, only when set; a project test in pull request 7366 found that the patched code rejects a mismatched issuer before any request with credentials. No test of the released 1.19.0 package is reported.

## Related records

- Related record: [fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4](../fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4/README.md)
- Related record: [chatcli-mcp-oauth-server-supplied-resource-indicator-cve-2026-123271](../chatcli-mcp-oauth-server-supplied-resource-indicator-cve-2026-123271/README.md)
- Related record: [mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj](../mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj/README.md)
- Related record: [fastmcp-ts-oauth-client-windows-browser-launcher-command-injection-from-mcp-server-metadata-ghsa-55mv-72ff-88r2](../fastmcp-ts-oauth-client-windows-browser-launcher-command-injection-from-mcp-server-metadata-ghsa-55mv-72ff-88r2/README.md)

## Scoring disposition

Cn-8, Cn-5 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-c5f5-r5g6-7g35 (published 2026-12-15) states that the OAuth and BrowserOAuth client providers in @prefecthq/fastmcp-ts before 1.19.0 accepted a pre-registered clientId and clientSecret without any way to say which authorization server they belong to, and sent them to whichever authorization server the MCP server advertised; a malicious or compromised MCP server could advertise one it controls, receive the secret and let its holder impersonate the OAuth client to the real authorization server. Clients without a clientSecret, including those using dynamic client registration, are stated as not exposed. The advisory states that upgrading alone does not protect: the new issuer option must also be set. A project test confirmed the flaw; no deployment observation, exploitation or victim is published. The case is in scope because the credential's destination is supplied by an untrusted MCP server to an MCP client, as in the admitted MCP Inspector OAuth metadata record. Trust in server-supplied authorization metadata is routed to Cn-8, and the exposure of the client's own OAuth identity credential to Cn-5, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-8, Cn-5) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory, even with a fix release and the project's own test, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The affected TypeScript OAuth class already looked up stored, dynamically registered client credentials by authorization server issuer, but it returned a pre-registered clientId and clientSecret before that lookup, with no issuer check. The secret therefore went to whichever authorization server the MCP server advertised. [Source](https://github.com/PrefectHQ/fastmcp/pull/7366): PR 7366, Files changed, ts/src/client/auth.ts, hunk @@ -249,9 +264,17 @@ in clientInformation(): the `if (this._clientId)` branch returned client_id and client_secret unchecked, while the unchanged line just below it, `const issuer = ctx?.issuer ?? (await this._lastIssuer())`, selects stored client information by issuer. The published npm package 1.18.2 (dist/client.js, clientInformation, lines 154-165) has the same code. The client documentation at the PR's base commit 4d3d9608 (ts/docs/clients/auth.mdx, OAuth section, 'Two hardening measures' paragraph) says stored credentials are keyed by issuer and that the old server's client credentials are never presented at a new authorization server.
- **Reach:** Account or added item. The client must first connect to a malicious or compromised MCP server that advertises an authorization server the attacker controls. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c5f5-r5g6-7g35): GHSA-c5f5-r5g6-7g35: Impact section.
- **Impact:** Data or action. The attacker receives the client secret and can impersonate that application to the real authorization server. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c5f5-r5g6-7g35): GHSA-c5f5-r5g6-7g35: Impact section.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-c5f5-r5g6-7g35 — fastmcp-ts: unpinned pre-registered clientSecret sent to a server-directed authorization server (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c5f5-r5g6-7g35)
- [PrefectHQ/fastmcp pull request 7366 — ts: add an issuer option for pre-registered OAuth clients (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7366)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
