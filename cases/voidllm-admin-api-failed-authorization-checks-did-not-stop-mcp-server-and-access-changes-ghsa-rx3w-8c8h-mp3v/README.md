# VoidLLM up to 0.0.34: failed authorization checks in the Admin API returned an error but did not stop the request, so any signed-in member could repoint or delete MCP servers or unblock their tools, and an organization admin could change other organizations' model and MCP access

**Date:** 2026-12-04

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the self-hosted VoidLLM proxy and MCP gateway (Go module github.com/voidmind-io/voidllm) up to and including 0.0.34, with its Admin API reachable by signed-in users and with registered MCP servers at global, organization or team scope. The principals are an authenticated user with the member role and, in deployments with several organizations, an administrator of another organization. No deployment, model or MCP server is identified.

**Outside boundary:** The later VoidLLM advisory on stored MCP server credentials that stay in place when a team admin changes the server address (GHSA-mxv9-3j6q-v294, published December 9, 2026, fixed in 0.0.37) is a different flaw and is not assessed here. The storing of unknown model names and overly wide allowlists is part of the same advisory; the maintainers state that runtime enforcement still applied the most restrictive level. No proof of concept, exploitation or victim is reported, and release 0.0.35 was not independently tested.

## Observation

VoidLLM is a self-hosted LLM proxy that also acts as a gateway to external MCP servers. Its repository advisory GHSA-rx3w-8c8h-mp3v, published December 4, 2026 with severity high, states that several Admin API handlers relied on helper functions that wrote an error response when an authorization or validation check failed but returned no error to the handler, which then performed the requested operation anyway. Because the client still received an error status, the change was not visible in the response. Three groups of operations were affected. On the MCP server routes, any authenticated user, including the member role, could update a server's URL and authentication, delete, activate, deactivate or test it, change its tool blocklist, and read servers they must not access, including global servers and servers of other organizations and teams. In deployments with several organizations, an organization admin could read and change the model access, MCP access and team model aliases of another organization's teams and API keys by putting their own organization ID in the path. Unknown model names and allowlists wider than the parent scope were stored although the request was rejected, while runtime enforcement still applied the most restrictive level. VoidLLM's documentation for 0.0.34 describes the member role as having no administrative capabilities and says a blocked tool is hidden from Code Mode and returns an error when called. The maintainers list 0.0.35 as fixed: the helpers now stop the handler, with regression tests for each affected endpoint and a static check for the pattern. They give no workaround apart from limiting Admin API access to trusted users, and advise reviewing MCP server settings and allowlists for unexpected changes.

### Observed or reported sequence

1. A signed-in user with the member role, or an administrator of another organization, sends an Admin API request for an MCP server or an access setting they may not manage.
2. The authorization helper writes an error response but does not tell the handler to stop.
3. The handler carries out the change, for example a new server address or a shorter tool blocklist, while the caller sees an error status.
4. Later tool calls through the gateway would use the changed server or tool settings; the advisory does not describe such calls.

### Controls reported as holding

- For allowlists, the advisory states that runtime enforcement still applied the most restrictive level, so an overly wide stored list did not by itself widen access.
- Sign-in was still required. No other control is reported to have stopped the changes before 0.0.35.

## Related records

- Related record: [sim-workflow-mcp-server-visibility-changeable-by-write-members-exposing-unauthenticated-serve-endpoint-cve-2026-135162](../sim-workflow-mcp-server-visibility-changeable-by-write-members-exposing-unauthenticated-serve-endpoint-cve-2026-135162/README.md)
- Related record: [ibm-contextforge-mcp-gateway-a2a-agent-update-state-delete-routes-ignore-api-token-team-scope-cve-2026-156321](../ibm-contextforge-mcp-gateway-a2a-agent-update-state-delete-routes-ignore-api-token-team-scope-cve-2026-156321/README.md)
- Related record: [agenta-mcp-gateway-path-substring-invite-check-cross-organization-mcp-tool-connections-ghsa-mrv3-5c39-74c9](../agenta-mcp-gateway-path-substring-invite-check-cross-organization-mcp-tool-connections-ghsa-mrv3-5c39-74c9/README.md)
- Related record: [amazon-mcp-gateway-registry-management-api-admin-scope-self-assignment-cve-2026-100307](../amazon-mcp-gateway-registry-management-api-admin-scope-self-assignment-cve-2026-100307/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The VoidLLM maintainers' repository advisory GHSA-rx3w-8c8h-mp3v (published December 4, 2026, severity high) states that up to 0.0.34 several Admin API handlers called helper functions that wrote a 403, 404 or 400 response when a check failed but returned no error, so the handler went on and carried out the request. Any authenticated user, including the member role, could therefore update the address and authentication of MCP servers, delete, activate, deactivate or test them, change their tool blocklist and read them, including global servers and those of other organizations and teams; an organization admin could read and change the model access, MCP access and model aliases of another organization's teams and keys. The caller still received an error status. No run, exploitation or victim is published. The case is in scope because these operations decide which MCP servers and tools the gateway offers to models and where tool calls are sent. A low-privileged user performing administrative changes is routed to Cn-2, and the missing limit between organizations and teams to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms VoidLLM, voidmind, Admin API and GHSA-rx3w-8c8h-mp3v. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.5–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Control beaten. The authorization helper ran and wrote an error response when the check failed, but the handler was not told to stop and carried out the change. [Source](https://github.com/voidmind-io/voidllm/security/advisories/GHSA-rx3w-8c8h-mp3v): Impact, first paragraph
- **Reach:** Account or added item. Any authenticated user, including one with the member role, could use the affected MCP server routes. [Source](https://github.com/voidmind-io/voidllm/security/advisories/GHSA-rx3w-8c8h-mp3v): Impact, MCP servers
- **Impact:** Data or action. Such a user could change an MCP server's address and authentication, delete it, or alter its tool blocklist, including servers of other organizations. [Source](https://github.com/voidmind-io/voidllm/security/advisories/GHSA-rx3w-8c8h-mp3v): Impact, MCP servers
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [voidmind-io/voidllm repository security advisory GHSA-rx3w-8c8h-mp3v — Admin API authorization checks did not stop request handling (published 2026-12-04)](https://github.com/voidmind-io/voidllm/security/advisories/GHSA-rx3w-8c8h-mp3v)
- [VoidLLM documentation at v0.0.34 — MCP servers (scope, authentication types, tool blocklist)](https://github.com/voidmind-io/voidllm/blob/v0.0.34/docs/mcp/servers.md)
- [VoidLLM documentation at v0.0.34 — RBAC (roles)](https://github.com/voidmind-io/voidllm/blob/v0.0.34/docs/security/rbac.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
