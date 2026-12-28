# FrontMCP named users by their token's subject without the issuer or tenant, so callers with the same subject elsewhere could share stored tool credentials, approvals, sessions and task results

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP server built with FrontMCP that accepts users from more than one token issuer, or that sets auth.tenant with an issuer that gives one user the same subject in several tenants. Affected versions: @frontmcp/sdk 1.11.1 to 1.15.0 for stored credentials; @frontmcp/sdk, auth, plugin-result-handles, plugin-codecall and plugin-approval up to 1.15.7 for approvals, consent and CodeCall state; @frontmcp/sdk and plugin-approval before 1.15.9 for tenants. The principal is a signed-in caller whose token carries the victim's subject under another issuer, or the same user's subject under another tenant. No deployment, issuer or connected service is identified.

**Outside boundary:** These are maintainer advisories with reproduction steps; no CVE, deployment, exploitation or victim is stated. Servers that accept users from a single issuer and do not set auth.tenant are not affected. In the tenant case a caller also needs the id of the other tenant's session or item, which the advisory says is in practice a user who saw it under that tenant; a different subject was refused in every case. Acceptance of tokens with a wrong issuer or audience (CVE-2026-67532) is a separate record: here the tokens are valid and the stored state is attributed to the wrong person or tenant. The fixed releases were not independently tested.

## Observation

Three agentfront/frontmcp repository security advisories describe FrontMCP attributing stored state to a user by too little of their identity. A token's subject is unique only within one issuer, and an issuer may give a user the same subject in several tenants. What the three share is an owner key that omitted the issuer or the tenant; what differs is the store and the missing part. GHSA-grcr-3gw4-qj78 (published 2026-12-03, medium, CWE-639) covers user-scoped credentials kept by authProvidersVault in transparent mode with several trusted issuers: in its reproduction a tool called by a second person with the same subject at issuer B receives the credential stored for the person at issuer A, so that caller's tool calls act on the connected service as the first person. It affects @frontmcp/sdk 1.11.1 to 1.15.0 and is fixed in 1.15.1. GHSA-49qj-h9p7-3qmj (published 2026-12-17, medium, CWE-287, CWE-639 and CWE-863) covers remembered client approval, tool consent, tool approvals, CodeCall state and Result Handles answers up to 1.15.7: one user could remember an approval for an unlisted OAuth client that then received the other user's tokens without the approval page, if that user followed the client's link, or, on requests without a verified session, could read kept CodeCall values and resume paused runs. It is fixed in 1.15.8. GHSA-9h4h-f5qw-c6q8 (published 2026-12-20, high, CWE-639 and CWE-863) covers servers with auth.tenant: in its reproduction a user with a token for tenant B and the id of a persistent session opened under tenant A lists, reads and cancels tenant A's task, while a different user gets a 404. It is fixed in 1.15.9. The two later advisories note that records stored before the upgrade must be cleared once or no longer match a caller.

### Observed or reported sequence

1. An operator runs a FrontMCP server that trusts more than one token issuer, or that separates tenants with auth.tenant.
2. A first user signs in, and the server stores a tool credential, an approval, a paused run or a session and task under a key that leaves out the issuer or the tenant.
3. A caller signs in with a valid token that carries the same subject from another trusted issuer, or from another tenant of the same issuer.
4. The server takes the caller for the owner, so a tool call uses the first user's credential, a remembered approval applies, or the other tenant's task can be read or cancelled.

### Controls reported as holding

- GHSA-grcr-3gw4-qj78 states that session-scoped credentials already included the issuer and were not affected.
- GHSA-9h4h-f5qw-c6q8 states that normal, non-persistent sessions are bound to the token they were opened with, and its reproduction shows a caller with a different subject getting a 404 for the same session id; these are the maintainers' statements.
- Releases 1.15.1, 1.15.8 and 1.15.9 are listed as fixed; the fixes were not independently tested and are not observed held controls.

## Related records

- Related record: [fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg](../fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg/README.md)
- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [frontmcp-transparent-auth-jwt-issuer-allowlist-and-missing-audience-check-mcp-route-bypass-cve-2026-67532](../frontmcp-transparent-auth-jwt-issuer-allowlist-and-missing-audience-check-mcp-route-bypass-cve-2026-67532/README.md)
- Related record: [frontmcp-sdk-client-set-task-id-skips-public-access-limits-on-tool-calls-ghsa-gc76-wq48-whjm](../frontmcp-sdk-client-set-task-id-skips-public-access-limits-on-tool-calls-ghsa-gc76-wq48-whjm/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Advisory. Three agentfront/frontmcp repository security advisories, none listing a CVE, describe one weakness: the key under which a FrontMCP server kept a user's state left out part of the caller's identity. In GHSA-grcr-3gw4-qj78 (published 2026-12-03, medium) stored upstream credentials that tools use were keyed by the token's subject alone, so two people with the same subject at two trusted issuers shared one credential. In GHSA-49qj-h9p7-3qmj (published 2026-12-17, medium) the same held for remembered client approvals, tool consent, tool approvals, CodeCall state and Result Handles answers. In GHSA-9h4h-f5qw-c6q8 (published 2026-12-20, high) the key had issuer and subject but no tenant, so with auth.tenant set the same user under another tenant owned a tenant's sessions, runs, questions, tasks and approvals. Each advisory publishes reproduction steps with their result; no deployment, exploitation or victim is reported. The case is in scope because the shared items are credentials attached to tool calls, approvals that release tool calls, and session, task and run state, reached by a principal who is not authorised. The boundary is routed to Cn-5 (binding of a caller's identity to sessions, credentials and approvals), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-5 admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with reproduction steps do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. User-scoped credentials were stored under the token subject alone; the issuer was never compared on this path, although session-scoped credentials already included it. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-grcr-3gw4-qj78): Details
- **Reach:** Account or added item. The caller needs a valid account at another trusted issuer with the same subject as the victim; the published vector gives low privileges over the network. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-grcr-3gw4-qj78): Affected configurations
- **Impact:** Data or action. The second caller's tool receives the first user's stored credential and can read and change data in that user's connected account. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-grcr-3gw4-qj78): Reproduction, step 3; Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [agentfront/frontmcp repository security advisory GHSA-grcr-3gw4-qj78 — User-scoped authProviders credentials were shared between users with the same sub at different trusted issuers (published 2026-12-03)](https://github.com/agentfront/frontmcp/security/advisories/GHSA-grcr-3gw4-qj78)
- [agentfront/frontmcp repository security advisory GHSA-49qj-h9p7-3qmj — Users with the same sub at two trusted issuers shared remembered client approval, consent and CodeCall state (published 2026-12-17)](https://github.com/agentfront/frontmcp/security/advisories/GHSA-49qj-h9p7-3qmj)
- [agentfront/frontmcp repository security advisory GHSA-9h4h-f5qw-c6q8 — with auth.tenant, the same user under another tenant owned a tenant's sessions, runs, questions, tasks and approvals (published 2026-12-20)](https://github.com/agentfront/frontmcp/security/advisories/GHSA-9h4h-f5qw-c6q8)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
