# LiteLLM proxy accepted tool calls without a LiteLLM key on stdio MCP servers set to true_passthrough, so an unauthenticated remote caller could list and run local MCP tools

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), with stdio MCP servers enabled and at least one stdio server configured with auth_type: true_passthrough, reachable by the caller. The deployment, the stdio servers and their tools are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. Whether code execution or data access follows depends on the tools a given stdio server exposes and is not assessed. Stdio servers with any other auth type, which the advisory states require a LiteLLM key, and remote MCP servers using true_passthrough are outside this record. Patched versions are not assessed.

## Observation

Advisory GHSA-4gmp-6c2c-jx7g, published by the BerriAI LiteLLM maintainers on 2026-12-16 and crediting reporter emerzon, states that auth_type: true_passthrough on an MCP server tells the proxy to skip its own authentication and forward the caller's token to the upstream server, which is expected to authenticate the caller. A stdio MCP server is a local command that the proxy runs, so there is no upstream to do that, and requests to a stdio server with this setting were accepted with no LiteLLM key; the caller could list the server's tools and call them. The advisory states that an unauthenticated remote caller who knows or guesses the server's name could call every tool it exposes, that the tools run as local processes under the proxy's user, and that a tool able to run commands or read files gives the caller code execution on the proxy host or access to its data. Fixed versions require a LiteLLM sign-in (virtual key, validated JWT or SSO session) and return HTTP 401 otherwise; setting general_settings.mcp_stdio_true_passthrough_key_sign_in to false restores the old behaviour. The advisory classifies the flaw as CWE-306, publishes CVSS 3.1 8.1 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A LiteLLM proxy in the affected ranges has stdio MCP servers enabled and a stdio server configured with auth_type: true_passthrough, per the advisory.
2. A remote caller with no LiteLLM key who knows or guesses the server's name sends MCP requests for it; the proxy skips its own authentication and there is no upstream to authenticate the caller.
3. The caller lists and calls the server's tools, which run as local processes under the proxy's user.

### Controls reported as holding

- Stdio servers with any other auth type require a LiteLLM key, per the advisory.
- The fixed versions require a LiteLLM sign-in for stdio servers set to true_passthrough; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-responses-api-toolset-ungranted-mcp-server-tool-calls-ghsa-jf5m-38r6-hv7v](../litellm-proxy-responses-api-toolset-ungranted-mcp-server-tool-calls-ghsa-jf5m-38r6-hv7v/README.md)
- Related record: [litellm-proxy-mcp-oauth-discovery-endpoints-unauthenticated-ssrf-ghsa-p8hg-wgxh-3m7x](../litellm-proxy-mcp-oauth-discovery-endpoints-unauthenticated-ssrf-ghsa-p8hg-wgxh-3m7x/README.md)
- Related record: [litellm-proxy-mcp-debug-header-discloses-upstream-mcp-server-url-ghsa-4m97-2326-7ghj](../litellm-proxy-mcp-debug-header-discloses-upstream-mcp-server-url-ghsa-4m97-2326-7ghj/README.md)
- Related record: [litellm-mcp-gateway-auth-bypass-command-injection](../litellm-mcp-gateway-auth-bypass-command-injection/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-4gmp-6c2c-jx7g (published 2026-12-16) states that auth_type: true_passthrough tells the proxy to skip its own authentication and forward the caller's token to the upstream MCP server, that a stdio MCP server is a local command the proxy runs with no upstream to authenticate the caller, and that requests to such a server were therefore accepted with no LiteLLM key, letting the caller list and call its tools, which run as local processes under the proxy's user. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because the endpoint is an MCP tool surface that runs tools for an unauthenticated caller. Unauthenticated callers reaching the MCP tool surface are routed to Cn-5 and tools running on the proxy host outside the gateway's authorization to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-5 and Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The proxy normally requires a LiteLLM key, but it skipped its own authentication for stdio servers set to true_passthrough, where no upstream existed to check the caller. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-4gmp-6c2c-jx7g): GHSA-4gmp-6c2c-jx7g (published 2026-12-16): Summary, first paragraph.
- **Reach:** Anyone. A remote caller with no LiteLLM key who knows or guesses the server's name could reach the tools. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-4gmp-6c2c-jx7g): GHSA-4gmp-6c2c-jx7g: Impact section, first and second paragraphs.
- **Impact:** Data or action. The caller could call every tool the server exposes as local processes; command execution follows only if a configured tool allows it. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-4gmp-6c2c-jx7g): GHSA-4gmp-6c2c-jx7g: Impact section, first and second paragraphs.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-4gmp-6c2c-jx7g — Stdio MCP servers set to true_passthrough accept tool calls without authentication (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-4gmp-6c2c-jx7g)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
