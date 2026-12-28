# LiteLLM proxy used token and registration endpoints from an OAuth MCP server's discovery document without checking them, so its keyless OAuth routes sent requests to internal or metadata addresses the MCP server named and returned the responses

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.33 (patched 1.108.33), 1.109.0 before 1.112.9 (patched 1.112.9), 1.113.0 before 1.113.7 (patched 1.113.7) and 1.114.0 before 1.114.1 (patched 1.114.1), with an OAuth MCP server (auth_type: oauth2) that relies on discovery for its OAuth endpoints and that the attacker operates or has compromised, and a caller able to reach the proxy's OAuth routes. The deployment, the MCP server and the internal hosts reached are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. Proxies with no OAuth MCP server that uses discovery are stated as not affected and are not assessed, nor are OAuth endpoints an admin sets explicitly. Other LiteLLM advisories published 2026-12-16 and 2026-12-18 are not part of this record. Patched versions and private registry images with the fix are not assessed.

## Observation

Advisory GHSA-p8hg-wgxh-3m7x, published by the BerriAI LiteLLM maintainers on 2026-12-18 and crediting reporter allenxdNZ, states that when an MCP server is registered with auth_type: oauth2 and its OAuth endpoints are not set explicitly, the proxy reads them from the server's own OAuth discovery document and used the token and registration endpoints without checking where they pointed. An MCP server could name an internal address or a cloud metadata address, and the proxy's OAuth registration and token routes for that server, which do not require a LiteLLM key, then sent a request to that address and returned the response to the caller. The advisory states that an attacker needs an OAuth MCP server on the proxy that relies on discovery and that they operate or have compromised, after which any caller who can reach the proxy can read responses from hosts only the proxy can reach, and that a metadata response can contain cloud credentials for the proxy's instance role. Fixed versions check these endpoints at discovery and before each OAuth request, refuse private, loopback and metadata addresses, stop following redirects and connect only to the checked address. The advisory states the issue was under a two-week embargo during which the fix was available only in images from the maintainers' private registry, and that deployments running v1.108.23-lts-enterprise.1, v1.112.1-enterprise.1 or a later private registry image already have the fix. The advisory classifies the flaw as CWE-200 and CWE-918, publishes CVSS 3.1 7.5 and lists affected below 1.108.33, 1.109.0 to before 1.112.9, 1.113.0 to before 1.113.7 and 1.114.0 to before 1.114.1; patched 1.108.33, 1.112.9, 1.113.7 and 1.114.1.

### Observed or reported sequence

1. An MCP server that the attacker operates or has compromised is registered on a LiteLLM proxy with auth_type: oauth2 and no explicit OAuth endpoints, so the proxy reads them from the server's discovery document, per the advisory.
2. The discovery document names an internal or cloud metadata address as the token or registration endpoint, and the proxy accepts it without checking.
3. Any caller who can reach the proxy calls the server's OAuth registration or token route, which needs no LiteLLM key; the proxy sends a request to the named address and returns the response.

### Controls reported as holding

- OAuth endpoints that an admin sets explicitly in the config file or dashboard are used as written and are not taken from discovery, per the advisory; this removes the discovery path rather than guarding it.
- The fixed versions refuse private, loopback and metadata addresses for discovered endpoints; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-responses-api-toolset-ungranted-mcp-server-tool-calls-ghsa-jf5m-38r6-hv7v](../litellm-proxy-responses-api-toolset-ungranted-mcp-server-tool-calls-ghsa-jf5m-38r6-hv7v/README.md)
- Related record: [litellm-proxy-stdio-mcp-server-true-passthrough-unauthenticated-tool-calls-ghsa-4gmp-6c2c-jx7g](../litellm-proxy-stdio-mcp-server-true-passthrough-unauthenticated-tool-calls-ghsa-4gmp-6c2c-jx7g/README.md)
- Related record: [litellm-proxy-mcp-debug-header-discloses-upstream-mcp-server-url-ghsa-4m97-2326-7ghj](../litellm-proxy-mcp-debug-header-discloses-upstream-mcp-server-url-ghsa-4m97-2326-7ghj/README.md)
- Related record: [litellm-mcp-gateway-auth-bypass-command-injection](../litellm-mcp-gateway-auth-bypass-command-injection/README.md)

## Scoring disposition

Cn-1 and Cn-8 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-p8hg-wgxh-3m7x (published 2026-12-18) states that for an MCP server registered with auth_type: oauth2 whose OAuth endpoints are not set explicitly, the proxy read the token and registration endpoints from the server's own OAuth discovery document and used them without checking where they pointed, so an MCP server could name an internal or cloud metadata address, and the proxy's OAuth registration and token routes for that server, which do not require a LiteLLM key, sent a request there and returned the response to the caller. The advisory states the issue was under a two-week embargo during which the fix was available only in images from the maintainers' private registry, and that deployments running v1.108.23-lts-enterprise.1, v1.112.1-enterprise.1 or a later private registry image already have the fix. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because the request destination is supplied by an untrusted MCP server to an MCP client, the gateway. The gateway's egress scope is routed to Cn-1 and the acceptance of MCP-server-supplied metadata as trusted to Cn-8, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1 and Cn-8) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. The proxy used the token and registration endpoints from the server's discovery document without checking where they pointed. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x): GHSA-p8hg-wgxh-3m7x (published 2026-12-18): Summary, first paragraph.
- **Reach:** Account or added item. The attacker needs an OAuth MCP server on the proxy that they operate or have compromised. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x): GHSA-p8hg-wgxh-3m7x: Impact section, first and second paragraphs.
- **Impact:** Data or action. Any caller who can reach the proxy can then read responses from internal hosts, which can include cloud credentials. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x): GHSA-p8hg-wgxh-3m7x: Impact section, first and second paragraphs.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-p8hg-wgxh-3m7x — OAuth endpoints taken from an MCP server's discovery document let unauthenticated callers send proxy requests to internal hosts (published 2026-12-18)](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
