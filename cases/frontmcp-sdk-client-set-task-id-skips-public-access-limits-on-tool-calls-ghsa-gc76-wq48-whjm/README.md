# FrontMCP servers skipped their access checks on a tool call that carried a task id, and any client could set one, so anonymous callers could run tools reserved for signed-in users

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP server built with @frontmcp/sdk before 1.14.0 on a session transport (Streamable HTTP, SSE, or stdio with a protocol revision before 2026-07-28) that sets auth.publicAccess, available from 1.10.0 and not on by default, to limit what anonymous callers may do. The principal is an anonymous MCP client. No deployment, tool set or client is identified.

**Outside boundary:** This is a maintainer advisory; no CVE, reproduction run, exploitation or victim is stated. Tools with their own authorities rule were still checked, per the advisory. The same mark also let a client call a tool meant only for the MCP Apps page and run a tool that requires a task without one; these are recorded as further effects of the same defect. Matching of publicAccess names between apps, and token issuer and audience checks, are separate advisories. Release 1.14.0 was not independently tested.

## Observation

The agentfront/frontmcp repository security advisory GHSA-gc76-wq48-whjm (published 2026-12-03, severity high, CWE-863) states that when FrontMCP runs a task, its task runner calls the tool again, and the tool flow let that second run skip the checks the first call had already passed. The flow recognised the second run by a task id that a client could also set in its own request through _meta, so any client could mark an ordinary tools/call that way. On a server that limits anonymous callers with auth.publicAccess, an anonymous caller could then run tools that publicAccess reserves for signed-in users, unless the tool has its own authorities rule, and avoid the publicAccess rate limit. The same mark let a client call a tool meant only for the MCP Apps page and run a tool that requires a task without one. Affected are servers using @frontmcp/sdk before 1.14.0 on a session transport; the publicAccess part affects servers that set that option, which exists from 1.10.0 and is not the default. The fix in 1.14.0 (pull request 1546) marks the task runner's own run inside the process, where a request cannot reach it, and drops a related task id that a request sends. Until the upgrade the advisory recommends giving each tool meant only for signed-in users its own authorities rule, which the flow still checks.

### Observed or reported sequence

1. An operator runs an MCP server built with @frontmcp/sdk before 1.14.0 and sets auth.publicAccess so that anonymous callers may use only some tools.
2. An anonymous client sends an ordinary tools/call for a tool reserved for signed-in users and puts a task id in the request's _meta field.
3. The server takes the request for its own task runner's second run and skips the access checks.
4. The tool runs for the anonymous caller, and the call is not counted against the anonymous rate limit.

### Controls reported as holding

- The advisory states that a tool with its own authorities rule was still checked on this path; this is the maintainers' statement, not a published test.
- The advisory lists 1.14.0 as fixed; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [frontmcp-transparent-auth-jwt-issuer-allowlist-and-missing-audience-check-mcp-route-bypass-cve-2026-67532](../frontmcp-transparent-auth-jwt-issuer-allowlist-and-missing-audience-check-mcp-route-bypass-cve-2026-67532/README.md)
- Related record: [bigcommerce-api-mcp-sse-routes-skipped-auth-token-store-data-tools-cve-2026-138034](../bigcommerce-api-mcp-sse-routes-skipped-auth-token-store-data-tools-cve-2026-138034/README.md)
- Related record: [frontmcp-user-identity-key-omits-issuer-or-tenant-shared-credentials-sessions-approvals-ghsa-grcr-3gw4-qj78](../frontmcp-user-identity-key-omits-issuer-or-tenant-shared-credentials-sessions-approvals-ghsa-grcr-3gw4-qj78/README.md)
- Related record: [frontmcp-codecall-approval-question-shows-only-first-500-characters-of-arguments-ghsa-hff9-fvp5-7x9m](../frontmcp-codecall-approval-question-shows-only-first-500-characters-of-arguments-ghsa-hff9-fvp5-7x9m/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The agentfront/frontmcp repository security advisory GHSA-gc76-wq48-whjm (published 2026-12-03, severity high, no CVE listed) states that in @frontmcp/sdk before 1.14.0 the server skipped the checks on a tools/call when the request named a task id in its _meta field, because its own task runner used that id to mark a second run of a call that had already been checked. Any client could set the same id. On a server that limits anonymous callers with auth.publicAccess, an anonymous caller could run tools reserved for signed-in users, unless the tool had its own authorities rule, and avoid the anonymous rate limit. The advisory is the maintainers' description; no reproduction run, exploitation or victim is published. The case is in scope because the skipped check decides who may run the server's MCP tools, and the caller is not authorised. The boundary is routed to Cn-2 (authorization bypass that reaches restricted tools) and Cn-1 (tool permissions of anonymous callers), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-2 and Cn-1 admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The tool flow skips the access checks when a call carries a task id, and a client could set that id in its own request. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-gc76-wq48-whjm): Impact, first and second paragraphs
- **Reach:** Anyone. An anonymous caller can send the marked request to a server that limits anonymous callers with the public access setting. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-gc76-wq48-whjm): Impact, second paragraph
- **Impact:** Data or action. The anonymous caller can run tools reserved for signed-in users, unless a tool has its own authorities rule, and avoid the rate limit. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-gc76-wq48-whjm): Impact, bullet list
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [agentfront/frontmcp repository security advisory GHSA-gc76-wq48-whjm — A client could skip publicAccess limits on tools/call (published 2026-12-03)](https://github.com/agentfront/frontmcp/security/advisories/GHSA-gc76-wq48-whjm)
- [agentfront/frontmcp pull request 1546 — mark the task runner's re-dispatch in-process, and apply enabled switches to agent tools and discovery (merged 2026-11-29)](https://github.com/agentfront/frontmcp/pull/1546)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
