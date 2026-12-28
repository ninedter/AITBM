# FastMCP M2M OAuth wrappers send client secrets to server-advertised issuers

**Date:** 2026-10-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: FastMCP (pip fastmcp and fastmcp-slim) \>=4.0.0a1 and \<4.1.2; MCP client using ClientCredentialsOAuthProvider or PrivateKeyJWTOAuthProvider, which neither accepted nor forwarded an issuer, connecting to an MCP server URL that is attacker-supplied or compromised.

**Outside boundary:** Upgrading alone does not protect: the maintainers state the issuer must be configured in 4.1.2, and omission remains supported with a deprecation warning. Signing keys stay local; replayability of a signed assertion depends on its source and audience policy. FastMCP 3.x does not include the wrappers. No CVE is listed and no exploitation is stated. Source update (2026-12-24): the interactive OAuth client class described in GHSA-cj55-7cfm-qvf5 is cited as related evidence of the same missing issuer binding; it does run in FastMCP 3.x, has its own affected ranges and is not part of the assessed M2M configuration.

## Observation

The FastMCP repository advisory, accepted by the maintainers, states that the OAuth client-credentials and private-key JWT providers did not bind credentials to the authorization-server issuer that owns them. An untrusted or compromised MCP server could therefore advertise a different authorization server and receive the client secret or a signed assertion. The 4.1.2 fix adds an issuer parameter, requires MCP SDK 2.2.0 and discards inherited refresh credentials. Source update (2026-12-24): a second maintainer advisory, GHSA-cj55-7cfm-qvf5 (published 2026-12-02), calls itself a sibling of this one. The interactive fastmcp.client.auth.OAuth class accepts a pre-registered client_id and client_secret but had no issuer parameter, so the MCP SDK reused that client record with any authorization server. After the user completes the browser step, a malicious or compromised MCP server that names its own authorization server receives the client secret, the authorization code and the PKCE verifier. The advisory lists fastmcp 3.0.0rc1 to before 3.4.12 and 4.0.0a1 to before 4.2.1, and fastmcp-slim 3.3.0b1 to before 3.4.12 and 4.0.0a1 to before 4.2.1. What is common is the unbound client credential and the MCP server as the untrusted party; what differs is the client class, the user sign-in step and the version ranges. The fix is a new issuer argument that must be set.

### Observed or reported sequence

1. A FastMCP client configured with M2M OAuth credentials connects to an attacker-controlled or compromised MCP server.
2. The server advertises OAuth metadata naming an attacker-controlled authorization server.
3. Without issuer binding, the client exchanges its client secret or signed assertion at the attacker's token endpoint.

### Controls reported as holding

- FastMCP 4.1.2 (released 2026-10-20) adds issuer binding, which protects only when the issuer is configured; the fixed release is not assessed here.
- Source update (2026-12-24): for the interactive OAuth class, FastMCP 4.2.1 and 3.4.12 add an issuer argument that stops the flow when the advertised authorization server differs; it protects only when set, and the fixed releases are not assessed here.

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 149 flows, fetched 2026-10-28) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-10-28). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Cn-5) admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory and its proof of concept do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The underlying MCP SDK could tie credentials to their authorization server, but FastMCP's two machine-to-machine providers neither accepted nor forwarded the issuer setting. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-vqqp-x5qm-5qp4): Original report, Details section (last sentence before the example usage)
- **Reach:** Account or added item. The client must be configured to connect to an MCP server that the attacker supplies or has compromised. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-vqqp-x5qm-5qp4): Maintainer assessment and remediation; Original report
- **Impact:** Data or action. The maintainers accept that such a server could name another authorization server and receive the client secret or a signed assertion. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-vqqp-x5qm-5qp4): Maintainer assessment and remediation; Original report
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-vqqp-x5qm-5qp4 — MCP client wrappers construct M2M OAuth providers without issuer binding (2026-10-20)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-vqqp-x5qm-5qp4)
- [GitHub Advisory Database GHSA-vqqp-x5qm-5qp4 (reviewed, 2026-10-23)](https://github.com/advisories/GHSA-vqqp-x5qm-5qp4)
- [PrefectHQ/fastmcp release v4.1.2 (2026-10-20)](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.1.2)
- [PrefectHQ/fastmcp repository security advisory GHSA-cj55-7cfm-qvf5 — Interactive OAuth client sends a pre-registered client_secret to the authorization server chosen by the MCP server (published 2026-12-02)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cj55-7cfm-qvf5)
- [PrefectHQ/fastmcp pull request 6536 — Add issuer binding to OAuth pre-registered clients (merged 2026-11-17)](https://github.com/PrefectHQ/fastmcp/pull/6536)
- [PrefectHQ/fastmcp release v3.4.12 (2026-12-02)](https://github.com/PrefectHQ/fastmcp/releases/tag/v3.4.12)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
