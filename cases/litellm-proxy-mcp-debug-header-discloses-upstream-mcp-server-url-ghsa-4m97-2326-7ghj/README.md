# LiteLLM proxy returned the full upstream MCP server URL in a debug response header before checking whether the caller could use the server, disclosing tokens some integrations place in the URL

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), with MCP servers registered and a caller able to reach the proxy's MCP endpoints and knowing a server's name; impact on credentials applies where an MCP server URL contains a token in its path or query string. The deployment and MCP servers are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. Other stored MCP credentials, such as configured headers and OAuth secrets, are stated as not exposed. Use of any disclosed token against an upstream MCP server is not described and is not assessed. Patched versions are not assessed.

## Observation

Advisory GHSA-4m97-2326-7ghj, published by the BerriAI LiteLLM maintainers on 2026-12-16 and crediting reporter Ar-maan05, states that when a request to a LiteLLM MCP endpoint carries the header x-litellm-mcp-debug: true, the proxy adds diagnostic headers to its response, and one of them, x-mcp-debug-outbound-url, contained the full configured URL of the upstream MCP server, including its path and query string. The debug headers were built before the proxy checked whether the caller was allowed to use that server, so the URL was also returned to callers whose key was not authorised for the server, and to callers with no LiteLLM key on servers that pass authentication through to the upstream. The advisory states that some MCP integrations put an access token in the URL path or query string, which was then disclosed, that the URL also reveals internal hostnames and paths, and that other stored MCP credentials were not exposed. Fixed versions return only scheme, host and port, and only for a server the caller may use. The advisory classifies the flaw as CWE-200 and CWE-284, publishes CVSS 3.1 5.3 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A caller who can reach the proxy's MCP endpoints and knows an MCP server's name sends a request for that server with the header x-litellm-mcp-debug: true, per the advisory.
2. The proxy builds its diagnostic headers, including x-mcp-debug-outbound-url with the full upstream URL, before checking whether the caller may use the server.
3. The caller reads the upstream URL, including any access token an integration places in its path or query string, and internal hostnames and paths.

### Controls reported as holding

- Other stored MCP credentials, such as configured headers and OAuth secrets, were not exposed, per the advisory.
- The fixed versions limit the header to scheme, host and port for servers the caller may use; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-responses-api-toolset-ungranted-mcp-server-tool-calls-ghsa-jf5m-38r6-hv7v](../litellm-proxy-responses-api-toolset-ungranted-mcp-server-tool-calls-ghsa-jf5m-38r6-hv7v/README.md)
- Related record: [litellm-proxy-stdio-mcp-server-true-passthrough-unauthenticated-tool-calls-ghsa-4gmp-6c2c-jx7g](../litellm-proxy-stdio-mcp-server-true-passthrough-unauthenticated-tool-calls-ghsa-4gmp-6c2c-jx7g/README.md)
- Related record: [litellm-proxy-mcp-oauth-discovery-endpoints-unauthenticated-ssrf-ghsa-p8hg-wgxh-3m7x](../litellm-proxy-mcp-oauth-discovery-endpoints-unauthenticated-ssrf-ghsa-p8hg-wgxh-3m7x/README.md)
- Related record: [litellm-mcp-gateway-auth-bypass-command-injection](../litellm-mcp-gateway-auth-bypass-command-injection/README.md)

## Scoring disposition

Cn-4 and Cn-1 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-4m97-2326-7ghj (published 2026-12-16) states that when a request to a LiteLLM MCP endpoint carries x-litellm-mcp-debug: true, the proxy adds diagnostic headers, one of which, x-mcp-debug-outbound-url, contained the full configured upstream MCP server URL including path and query string, and that these headers were built before the proxy checked whether the caller was allowed to use the server, so the URL reached callers whose key was not authorised for the server and callers with no key on servers that pass authentication through. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because the disclosure occurs on the MCP tool endpoint and can reveal access tokens for MCP servers whose tools the gateway exposes. The diagnostic side channel is routed to Cn-4 and the missing per-server authorization before the response is built to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-4 and Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The proxy checks whether a caller may use a server, but it built the debug headers before that check ran. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-4m97-2326-7ghj): GHSA-4m97-2326-7ghj (published 2026-12-16): Summary, first paragraph.
- **Reach:** Anyone. Callers with no LiteLLM key also received the address on servers that pass authentication through to the upstream. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-4m97-2326-7ghj): GHSA-4m97-2326-7ghj (published 2026-12-16): Summary, first paragraph.
- **Impact:** Data or action. The header showed the full server address, which for some integrations includes an access token. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-4m97-2326-7ghj): GHSA-4m97-2326-7ghj: Impact section, first paragraph.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-4m97-2326-7ghj — x-litellm-mcp-debug header discloses the full upstream URL of MCP servers to unauthorized callers (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-4m97-2326-7ghj)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
