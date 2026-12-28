# ORBIT exposed its API routes as unauthenticated MCP tools at /mcp and kept them local only by the client-supplied Host header, so a remote caller sending Host: localhost could reach them

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: schmitech ORBIT up to 2.23.0 (advisory; patched 2.23.1) with auth.require_authenticated_user false, so that an auto-generated FastMCP server is mounted at /mcp over the gateway's FastAPI routes, its HTTP port reachable from the attacker's network position, and MCPHostValidationMiddleware as the only restriction on /mcp. The deployment, configured adapters, models and MCP clients are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's source analysis and a proof-of-concept initialize request without output, a fix commit, a CHANGELOG entry and a CNA record (CVE-2026-152634, published 2026-12-15; none was found on 2026-12-13); no run output, deployment, exploitation or victim is stated. Which exposed operations succeed through /mcp in a given deployment is not demonstrated. Deployments with auth.require_authenticated_user set to true fall outside the condition the advisory states and are not assessed. The admin-route API-key, file_ids retrieval, voice WebSocket and operator-role flaws are separate records. ORBIT 2.23.1 and later are not assessed.

## Observation

Advisory GHSA-4jqg-h6hg-7wgv, published by the schmitech/orbit maintainers on 2026-12-12 and crediting reporter Vortexx9, states that in ORBIT up to 2.23.0, when auth.require_authenticated_user is false (the default in config/config.yaml, per the advisory), InferenceServer.__init__ (server/inference_server.py lines 137-179) calls FastMCP.from_fastapi(self.app) after configure_routes, so every FastAPI route on the app, including /admin/*, /auth/*, /api/files/* and /v1/chat, is exposed as an MCP tool under /mcp, outside the /admin prefix that AdminIpAllowlistMiddleware enforces. The advisory cites ORBIT's own note in server/services/mcp_auth_policy.py that the /mcp mount bypasses its normal API-key and user authentication. To keep /mcp local, ORBIT relies on MCPHostValidationMiddleware (server/middleware/mcp_host_validation_middleware.py lines 36-54), which compares only the Host header with localhost, 127.0.0.1, [::1] and configured extra hosts and never checks request.client.host, so a remote caller sending Host: localhost passes. The advisory lists affected \<= 2.23.0 and patched 2.23.1, classifies the flaw as CWE-290 and publishes CVSS 3.1 8.2. Maintainer commit 5fe85bc (2026-12-12), released in 2.23.1, requires a loopback client address or one inside the new security.mcp.allowed_client_networks for /mcp, rejects forwarded-address headers not supplied by a trusted proxy and runs Uvicorn without proxy-header rewriting. CVE-2026-152634 (CNA VulnCheck), published on 2026-12-15, describes the same flaw and publishes CVSS 3.1 9.1 and CVSS 4.0 9.3.

### Observed or reported sequence

1. An ORBIT deployment up to 2.23.0 runs with auth.require_authenticated_user false, so an auto-generated FastMCP server at /mcp exposes the gateway's FastAPI routes as MCP tools without ORBIT's API-key or user authentication, per the advisory.
2. A remote caller who can reach the HTTP port sends MCP requests to /mcp with Host: localhost; MCPHostValidationMiddleware checks only that header and accepts the request.
3. The caller interacts with the MCP server and its exposed operations, which the maintainers' fix commit describes as every route exposed as an MCP tool.

### Controls reported as holding

- MCPHostValidationMiddleware refused requests whose Host header was not a local name with 421 Misdirected Request, per the advisory's code excerpt; it did not bound a caller who supplies Host: localhost.
- AdminIpAllowlistMiddleware applies to the /admin prefix, per the advisory, but /mcp sits outside it.
- Commit 5fe85bc in 2.23.1 restricts /mcp by client address; it was not independently tested and is not an observed held control.

## Related records

- Related record: [orbit-ai-gateway-inference-api-key-accepted-on-admin-routes-system-prompt-and-adapter-takeover-cve-2026-136189](../orbit-ai-gateway-inference-api-key-accepted-on-admin-routes-system-prompt-and-adapter-takeover-cve-2026-136189/README.md)
- Related record: [orbit-ai-gateway-chat-file-ids-cross-tenant-document-read-and-decryption-cve-2026-150647](../orbit-ai-gateway-chat-file-ids-cross-tenant-document-read-and-decryption-cve-2026-150647/README.md)
- Related record: [orbit-ai-gateway-realtime-voice-websocket-skips-api-key-paid-model-use-and-session-lockout-ghsa-3rf4-wv64-52j3](../orbit-ai-gateway-realtime-voice-websocket-skips-api-key-paid-model-use-and-session-lockout-ghsa-3rf4-wv64-52j3/README.md)
- Related record: [orbit-ai-gateway-operator-role-stdio-mcp-server-and-adapter-class-import-host-code-execution-ghsa-w4cx-pc8q-3cf3](../orbit-ai-gateway-operator-role-stdio-mcp-server-and-adapter-class-import-host-code-execution-ghsa-w4cx-pc8q-3cf3/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The schmitech/orbit maintainers' repository advisory GHSA-4jqg-h6hg-7wgv (published 2026-12-12) states that in ORBIT up to 2.23.0, when auth.require_authenticated_user is false (which the advisory gives as the default in config/config.yaml), the inference server mounts an auto-generated FastMCP server at /mcp with FastMCP.from_fastapi after all routes are registered, so every FastAPI route, including /admin/*, /auth/*, /api/files/* and /v1/chat, is exposed as an MCP tool; that ORBIT's own code notes the /mcp mount bypasses its normal API-key and user authentication; and that MCPHostValidationMiddleware, meant to keep /mcp local, checks only the client-controlled Host header and never the client address, so a remote caller sending Host: localhost reaches /mcp. The maintainers' fix commit 5fe85bc and the 2.23.1 CHANGELOG entry state that such a caller could invoke every route exposed as an MCP tool. The advisory gives a proof-of-concept initialize request but publishes no run output; no deployment observation, exploitation or victim is published. No CVE record was found on 2026-12-13; CVE-2026-152634 (CNA VulnCheck) was published on 2026-12-15. The case is in scope because the endpoint is an MCP tool surface that invokes the gateway's chat, file and administration operations for an unauthenticated caller. Unauthenticated callers reaching the MCP tool surface are routed to Cn-5, and a local-only restriction that a network caller passes to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-13); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-5, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a proof of concept without published output, a fix commit and a CNA record do not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. ORBIT has API-key and user authentication, but the /mcp mount bypasses it by default and relies only on a Host header that the caller supplies. [Source](https://github.com/schmitech/orbit/security/advisories/GHSA-4jqg-h6hg-7wgv): GHSA-4jqg-h6hg-7wgv (published 2026-12-12): Summary, first and second paragraphs; Details item 1.
- **Reach:** Anyone. A remote caller without credentials reaches the MCP server by sending a request with the Host header set to localhost. [Source](https://github.com/schmitech/orbit/security/advisories/GHSA-4jqg-h6hg-7wgv): GHSA-4jqg-h6hg-7wgv: Summary, second paragraph; Details item 2; Impact section.
- **Impact:** Data or action. The fix commit says a remote caller who sent a localhost Host header could invoke every route that the gateway exposed as an MCP tool. [Source](https://github.com/schmitech/orbit/commit/5fe85bc7729c7ab3e8786cd922a555561d8dc457): Commit 5fe85bc (2026-12-12): commit message, first paragraph; CHANGELOG.md diff, Unreleased, Security, first item.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [schmitech/orbit repository security advisory GHSA-4jqg-h6hg-7wgv — Remote Authentication Bypass on /mcp Endpoint via Spoofable Host Header in MCPHostValidationMiddleware (published 2026-12-12)](https://github.com/schmitech/orbit/security/advisories/GHSA-4jqg-h6hg-7wgv)
- [schmitech/orbit commit 5fe85bc7729c7ab3e8786cd922a555561d8dc457 — GHSA-4jqg-h6hg-7wgv restrict /mcp by client IP (2026-12-12)](https://github.com/schmitech/orbit/commit/5fe85bc7729c7ab3e8786cd922a555561d8dc457)
- [schmitech/orbit CHANGELOG.md at tag v2.23.1 — section 2.23.1 (2026-12-12), Security](https://github.com/schmitech/orbit/blob/v2.23.1/CHANGELOG.md)
- [CVE-2026-152634 record (CNA VulnCheck, published 2026-12-15, read 2026-12-24)](https://cveawg.mitre.org/api/cve/CVE-2026-152634)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
