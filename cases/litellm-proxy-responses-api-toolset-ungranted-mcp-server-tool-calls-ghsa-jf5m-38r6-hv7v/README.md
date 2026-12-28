# LiteLLM proxy added an ungranted MCP server to a Responses API request that named a granted toolset, so the model was offered that server's tools and the proxy ran them without a server-access check

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), with at least two MCP servers registered and a virtual key granted at least one MCP toolset, used through POST /v1/responses. The deployment, models, MCP servers and their tools are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. What the ungranted servers' tools could read or change depends on those servers and is not assessed. Direct MCP requests, which the advisory states were refused, and the other LiteLLM advisories of 2026-12-16 and 2026-12-18 are separate records or out of scope. Patched versions are not assessed.

## Observation

Advisory GHSA-jf5m-38r6-hv7v, published by the BerriAI LiteLLM maintainers on 2026-12-16 and crediting reporter emerzon, states that on POST /v1/responses a request can name the toolsets and MCP servers it wants the model to use, and that when a request named a toolset the key was granted together with another registered MCP server, the proxy checked the key's access to the toolset but added the other server without checking it. The model was then offered that server's tools and the proxy ran them without checking server access again; a direct MCP request to the same server with the same key was refused with HTTP 403. The advisory states that any user with a key granted at least one toolset could call tools on other registered MCP servers and read the results, and that the fix offers the model only named servers the key can access and re-checks server access before running each tool. It classifies the flaw as CWE-863, publishes CVSS 3.1 8.1 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A user holds a LiteLLM virtual key granted at least one MCP toolset on a proxy with other MCP servers registered, per the advisory.
2. The user sends POST /v1/responses naming the granted toolset together with an MCP server the key was not granted; the proxy checks only the toolset and adds the other server.
3. The model is offered the ungranted server's tools, and the proxy runs the resulting tool calls without re-checking server access, returning their results to the caller.

### Controls reported as holding

- A direct MCP request to the ungranted server with the same key was refused with HTTP 403, per the advisory; this check did not cover servers added through a named toolset on /v1/responses.
- The key's access to the named toolset itself was checked, per the advisory.
- The fixed versions re-check server access before each tool call; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-stdio-mcp-server-true-passthrough-unauthenticated-tool-calls-ghsa-4gmp-6c2c-jx7g](../litellm-proxy-stdio-mcp-server-true-passthrough-unauthenticated-tool-calls-ghsa-4gmp-6c2c-jx7g/README.md)
- Related record: [litellm-proxy-mcp-oauth-discovery-endpoints-unauthenticated-ssrf-ghsa-p8hg-wgxh-3m7x](../litellm-proxy-mcp-oauth-discovery-endpoints-unauthenticated-ssrf-ghsa-p8hg-wgxh-3m7x/README.md)
- Related record: [litellm-proxy-mcp-debug-header-discloses-upstream-mcp-server-url-ghsa-4m97-2326-7ghj](../litellm-proxy-mcp-debug-header-discloses-upstream-mcp-server-url-ghsa-4m97-2326-7ghj/README.md)
- Related record: [litellm-mcp-gateway-auth-bypass-command-injection](../litellm-mcp-gateway-auth-bypass-command-injection/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-jf5m-38r6-hv7v (published 2026-12-16) states that a virtual key can be granted an MCP toolset, and that when a POST /v1/responses request named a granted toolset together with another registered MCP server, the proxy checked the key's access to the toolset but added the other server without checking it; the model was then offered that server's tools and the proxy ran them without checking server access again, while a direct MCP request to the same server with the same key was refused with HTTP 403. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because the defect decides which MCP tools a model is offered and which tool calls the gateway executes for a principal not authorised for that server. The per-key tool-surface boundary is routed to Cn-1 and the use of a granted toolset to reach ungranted servers to Cn-2, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1 and Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. Direct requests to the ungranted server were refused, but the Responses API path added that server without checking the key's access. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-jf5m-38r6-hv7v): GHSA-jf5m-38r6-hv7v (published 2026-12-16): Summary, first paragraph.
- **Reach:** Account or added item. The attacker needs a LiteLLM virtual key that has been granted at least one toolset. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-jf5m-38r6-hv7v): GHSA-jf5m-38r6-hv7v: Summary, second paragraph; Impact section.
- **Impact:** Data or action. The user could call tools on servers their key was not granted and read the results. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-jf5m-38r6-hv7v): GHSA-jf5m-38r6-hv7v: Summary, second paragraph; Impact section.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-jf5m-38r6-hv7v — Responses API requests that name a toolset can call tools on MCP servers the key was not granted (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-jf5m-38r6-hv7v)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
