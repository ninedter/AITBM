# LongMemory's dashboard proxy checked the request path before it was normalised, so a path with '..' could pass the allowlist and reach the MCP endpoint with the server's API key attached

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the LongMemory dashboard (a Next.js web application) up to 2.1.3, configured with the API key of a LongMemory server and reachable by users who are not meant to hold that key or use the server's /mcp endpoint. The affected component is the proxy route dashboard/app/api/longmemory/[...path]/route.ts. No deployment, agent or model is identified.

**Outside boundary:** This is a maintainer-published advisory with a unit-level check; no exploitation or victim is stated and no CVE is listed. The proxy has no caller authentication of its own and forwards /v1/* by design, so access to the memory REST routes through the dashboard is not the bypass; the bypass is reaching /mcp and other routes outside /v1. The advisory does not show an MCP call completing through the proxy. The missing API-key check at startup and the missing Host check are separate records. Releases 2.1.4 and 2.1.5 were not independently tested.

## Observation

The CaviraOSS/LongMemory repository security advisory GHSA-jg67-4fc9-jcv3 (published 2026-12-22, severity high) concerns the dashboard's catch-all proxy route, which attaches the server's x-api-key header and forwards only /health and /v1/* requests. A comment in the source explains why: /mcp is a privileged, stateful transport and the route has no caller authentication of its own. The function isProxyAllowed() tested only whether the joined path started with v1/. The code then built the target with new URL(), which removes '..' segments, and encodeURIComponent leaves dots unchanged. The advisory's check passes the segments v1, .. and mcp: the function returns true, the resulting URL path is /mcp, and the request is forwarded with the server's key instead of being refused with 403. The advisory states that this lets any dashboard caller invoke /mcp, and any other route outside /v1, with the server's key. It publishes CVSS 3.1 7.4, lists versions up to 2.1.3 as affected and no patched version. The notes for release 2.1.4, published the same day, name this advisory as closed: the proxy now validates the normalised path segments and the final target URL. Release 2.1.5, published later the same day, adds that the proxy requires a bearer token from its caller.

### Observed or reported sequence

1. A LongMemory dashboard up to 2.1.3 holds the server's API key and can be loaded by a user who is not meant to have that key or to use the MCP endpoint.
2. The user sends a request to the dashboard's proxy route with an encoded parent-directory segment, so that the route receives the segments v1, .. and mcp.
3. The path check sees a path that starts with v1/ and allows it; building the target URL then removes the '..' segment, and the request goes to /mcp with the server's API key, per the advisory.

### Controls reported as holding

- None observed. The path limit existed but was applied to the path before normalisation. The advisory proposes checking both the segments and the final URL, and the 2.1.4 release notes describe that change; it was not independently tested.

## Related records

- Related record: [longmemory-api-key-exposure-guard-skipped-ipv6-wildcard-bind-and-serve-cli-overrides-unauthenticated-agent-memory-ghsa-5cgj-33x7-4738](../longmemory-api-key-exposure-guard-skipped-ipv6-wildcard-bind-and-serve-cli-overrides-unauthenticated-agent-memory-ghsa-5cgj-33x7-4738/README.md)
- Related record: [longmemory-local-http-server-no-host-check-dns-rebinding-web-page-reads-and-writes-agent-memory-ghsa-w2xq-8p5x-38wq](../longmemory-local-http-server-no-host-check-dns-rebinding-web-page-reads-and-writes-agent-memory-ghsa-w2xq-8p5x-38wq/README.md)
- Related record: [open-webui-terminal-proxy-user-chosen-path-reaches-other-policies-and-terminals-admin-api-cve-2026-54017](../open-webui-terminal-proxy-user-chosen-path-reaches-other-policies-and-terminals-admin-api-cve-2026-54017/README.md)
- Related record: [mission-control-mcp-server-tool-ids-interpolated-into-api-paths-and-docs-memory-root-traversal-ghsa-hc99-4w4v-3r4g](../mission-control-mcp-server-tool-ids-interpolated-into-api-paths-and-docs-memory-root-traversal-ghsa-hc99-4w4v-3r4g/README.md)
- Related record: [apache-apisix-mcp-endpoint-undeclared-route-proxy-cve-2026-124726](../apache-apisix-mcp-endpoint-undeclared-route-proxy-cve-2026-124726/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The LongMemory maintainers' repository security advisory GHSA-jg67-4fc9-jcv3 (published 2026-12-22, severity high, CWE-22 and CWE-863, no CVE listed) states that the dashboard's proxy adds the server's API key to each request it forwards and limits forwarding to /health and /v1/* so that callers cannot reach /mcp. The limit was checked on the path as received, but the path was normalised afterwards when the target URL was built, so a path such as v1/../mcp passed the check and was forwarded to /mcp with the key. The advisory describes a unit-level check of the path handling, not a run against a live dashboard. No deployment observation, exploitation or victim is published. The case is in scope because the bypassed limit stands in front of the server's MCP endpoint, and so of MCP tool use, for a caller who holds no API key. Use of the server's key on a route the caller may not use is routed to Cn-2, and the failed route limit to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; under the library's scoring rule an advisory without a published run carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The proxy allowlist refuses /mcp but tests the path before normalization, so v1/../mcp passes the prefix check and resolves to /mcp. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-jg67-4fc9-jcv3): Root Cause, items 1 to 3; Proof of concept, steps 1 to 3
- **Reach:** Anyone. The proxy route has no caller authentication, so any dashboard caller can use the path; the advisory vector lists network access and no privileges. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-jg67-4fc9-jcv3): Impact section; CVSS vector of the advisory
- **Impact:** Data or action. The advisory states that any dashboard caller can invoke the privileged /mcp endpoint, authenticated with the server's injected API key. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-jg67-4fc9-jcv3): Impact section, last paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [CaviraOSS/LongMemory repository security advisory GHSA-jg67-4fc9-jcv3 — Dashboard proxy allowlist does not account for URL dot-segment normalization before forwarding with the server API key (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-jg67-4fc9-jcv3)
- [CaviraOSS/LongMemory release V2.1.4 — release notes listing the closed advisories (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/releases/tag/V2.1.4)
- [CaviraOSS/LongMemory release V2.1.5 — release notes, Dashboard & CLI section (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/releases/tag/V2.1.5)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
