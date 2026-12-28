# FastMCP for TypeScript staticTokenVerifier accepted inherited object property names such as toString as bearer tokens, so an unauthenticated client could list and call MCP tools without their own scope checks

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an HTTP MCP server built on @prefecthq/fastmcp-ts before 1.19.0 (advisory; patched 1.19.0) that authenticates clients with staticTokenVerifier over an ordinary object token map and exposes tools, resources or prompts without their own requireScopes checks. The deployment, exposed components, models and MCP clients are not identified.

**Outside boundary:** This is a maintainer repository advisory with example token names; no CVE identifier, deployment, exploitation or victim is stated. Servers using other verifiers, and components protected by requireScopes, are stated as not affected. Version 1.19.0 and later are not assessed.

## Observation

Advisory GHSA-9r2p-wqjm-p73w, published by the PrefectHQ/fastmcp maintainers on 2026-12-15 and crediting reporters Antoine Gaubil (Konvu) and urriz065, who reported it independently, states that staticTokenVerifier in @prefecthq/fastmcp-ts looked up the bearer token as a property of the configured token map without checking that the map defines it, so inherited names such as toString, constructor and __proto__ were accepted as valid tokens when the map was an ordinary object. It states that an unauthenticated client could pass the bearer check of an HTTP server that uses staticTokenVerifier and list and call anything without its own scope check, while the accepted token has no scopes so requireScopes components still rejected it. The advisory lists @prefecthq/fastmcp-ts before 1.19.0 as affected and 1.19.0 as patched, classifies the flaw as CWE-287, publishes CVSS 3.1 5.3, and states that 1.19.0 (pull request 7365) accepts only tokens listed in the map, with a prototype-less map as the workaround.

### Observed or reported sequence

1. An HTTP MCP server on @prefecthq/fastmcp-ts before 1.19.0 authenticates clients with staticTokenVerifier over an ordinary object token map.
2. An unauthenticated client presents an inherited property name such as toString as its bearer token.
3. The bearer check accepts it, and the client lists and calls tools and other components that have no scope check of their own, per the advisory.

### Controls reported as holding

- Components protected by requireScopes still rejected the scopeless token, per the advisory.
- Servers using other verifiers are not affected, per the advisory.
- Accepting only tokens the map defines in 1.19.0 is described by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)
- Related record: [orbit-ai-gateway-fastmcp-mcp-mount-spoofed-host-header-unauthenticated-remote-tool-access-ghsa-4jqg-h6hg-7wgv](../orbit-ai-gateway-fastmcp-mcp-mount-spoofed-host-header-unauthenticated-remote-tool-access-ghsa-4jqg-h6hg-7wgv/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-9r2p-wqjm-p73w (published 2026-12-15) states that staticTokenVerifier in @prefecthq/fastmcp-ts before 1.19.0 looked up the bearer token as a property of the configured token map without checking that the map itself defines it, so with an ordinary object as the map, inherited names such as toString, constructor and __proto__ were accepted as valid tokens. An unauthenticated client could then pass the bearer check of an HTTP server using staticTokenVerifier and list and call anything without a scope check of its own; components protected by requireScopes still rejected the scopeless token. The project's automated review reports that 1.18.2 accepted such names; no deployment, exploitation or victim is published. The case is in scope because the broken authentication check guards an MCP server's tool listing and invocation. Unauthenticated callers reaching the MCP tool surface are routed to Cn-5, as a candidate only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-5) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory, a fix release and a short test report in the fix pull request do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Control beaten. The bearer-token check ran on the supplied token but accepted names that ordinary objects inherit, such as toString, constructor and __proto__, so an unauthenticated client could pass it. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-9r2p-wqjm-p73w): Advisory, Summary and Impact sections
- **Reach:** Anyone. An unauthenticated client could pass the bearer check of an HTTP server that uses this verifier. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-9r2p-wqjm-p73w): GHSA-9r2p-wqjm-p73w: Impact section.
- **Impact:** Data or action. The client could list and call any tool or other component that has no scope check of its own. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-9r2p-wqjm-p73w): GHSA-9r2p-wqjm-p73w: Impact section.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-9r2p-wqjm-p73w — fastmcp-ts: staticTokenVerifier accepts inherited Object.prototype names (e.g. toString) as valid bearer tokens (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-9r2p-wqjm-p73w)
- [PrefectHQ/fastmcp pull request 7365 — ts: staticTokenVerifier accepts only the tokens in its map (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7365)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
