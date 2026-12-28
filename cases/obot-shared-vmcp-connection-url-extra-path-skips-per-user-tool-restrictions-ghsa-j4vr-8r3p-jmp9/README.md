# Obot 0.26.0 to 0.28.2 accepted an extra path on a virtual MCP server's connection URL, so a user could list and call tools that an administrator had withheld from them

**Date:** 2026-12-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Obot 0.26.0 through 0.28.2 with a vMCP that is shared between users and limits which of a component server's tools some of them can use, reached by a signed-in user who already has access to that vMCP and has a connection of their own to one of its components. No deployment, organisation, model or AI client is identified.

**Outside boundary:** This is a maintainer advisory; no CVE, test run, exploitation or victim is stated. Deployments that limit no tools per user on any vMCP are not affected, and the advisory states that a user could not reach vMCPs they had no access to, other users' connections or other users' credentials. The other Obot defects in the library (a user renamed to anonymous, OAuth account linking, OAuth resource metadata and catalog URL templates) are separate boundaries. The fixed release was not independently tested.

## Observation

The Obot maintainers' repository advisory GHSA-j4vr-8r3p-jmp9, published on December 9, 2026, describes a way around per-user tool limits on a virtual MCP server. A vMCP combines selected tools from one or more MCP servers behind one URL, and an administrator can grant each user only some of a component's tools. Obot accepted connection URLs with a path after the vMCP's ID, checked only that the user could connect to the vMCP, and forwarded the request to that path inside Obot with the vMCP's internal credential. By naming their own connection to one of the vMCP's components in that path, a user reached the component directly, and the per-user restrictions did not run. The user could then call any tool of any component in that vMCP with their own connection and credentials for it. The advisory states that audit logs record these calls as normal successful vMCP calls, so they look the same as permitted ones. It lists 0.26.0 through 0.28.2 as affected and rates the issue CVSS 3.1 8.1. Version 0.29.0, released on December 4, 2026, no longer accepts a path after the vMCP's ID. No CVE is listed, and no exploitation is reported.

### Observed or reported sequence

1. An administrator shares a vMCP and withholds some of a component server's tools from a user, who can still connect to the vMCP.
2. The user sends a request to the vMCP's connection URL with an added path that names their own connection to one of its components.
3. Obot checks that the user may connect to the vMCP and forwards the request to that path with the vMCP's internal credential.
4. The component server answers without the per-user tool restrictions, so the user can list and call the withheld tools.

### Controls reported as holding

- The advisory states that users could not reach vMCPs they had no access to, other users' connections or other users' credentials; this is the maintainers' statement, not a published test.
- None observed on the affected path. Version 0.29.0 rejects a path after the vMCP's ID; that is remediation and was not independently tested.

## Related records

- Related record: [obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654](../obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654/README.md)
- Related record: [litellm-proxy-responses-api-toolset-ungranted-mcp-server-tool-calls-ghsa-jf5m-38r6-hv7v](../litellm-proxy-responses-api-toolset-ungranted-mcp-server-tool-calls-ghsa-jf5m-38r6-hv7v/README.md)
- Related record: [mcp-atlassian-enabled-tools-and-toolsets-filter-tool-list-but-not-tool-calls-cve-2026-77243](../mcp-atlassian-enabled-tools-and-toolsets-filter-tool-list-but-not-tool-calls-cve-2026-77243/README.md)
- Related record: [obot-mcp-server-oauth-callback-unbound-initiator-upstream-account-linking-cve-2026-145653](../obot-mcp-server-oauth-callback-unbound-initiator-upstream-account-linking-cve-2026-145653/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The Obot maintainers' repository advisory GHSA-j4vr-8r3p-jmp9 (published 2026-12-09, severity high, CVSS 3.1 8.1, CWE-863, no CVE listed) states that a virtual MCP server (vMCP) can give each user access to only some of a component server's tools, and that in Obot 0.26.0 through 0.28.2 a user with access to a shared vMCP could send requests through an extra path on its connection URL and then list and call every tool of its component servers, including tools an administrator had withheld. Obot checked only that the user could connect to the vMCP and forwarded the request to the added path with the vMCP's internal credential, while the per-user tool restrictions apply only to requests that go through the vMCP itself. The case is in scope because the skipped check decides which MCP tools a user may run, and because the defect sits on the MCP tool surface. The authorization bypass through an alternate path is routed to Cn-2 and the per-user tool permissions to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms vMCP, virtual MCP and GHSA-j4vr-8r3p-jmp9 (the Obot case there covers two other flaws, a user renamed to anonymous and an unbound sign-in link); that keyword search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published test run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. Per-user tool restrictions ran only on requests through the virtual server itself, so requests with an added path reached the component without them. [Source](https://github.com/obot-platform/obot/security/advisories/GHSA-j4vr-8r3p-jmp9): Details section
- **Reach:** Account or added item. The attacker must be a signed-in user who already has access to the shared virtual server. [Source](https://github.com/obot-platform/obot/security/advisories/GHSA-j4vr-8r3p-jmp9): Section 'Am I affected?'
- **Impact:** Data or action. A user could list and call every tool of the component servers, including tools that an administrator had withheld. [Source](https://github.com/obot-platform/obot/security/advisories/GHSA-j4vr-8r3p-jmp9): Summary and Impact sections
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [obot-platform/obot repository security advisory GHSA-j4vr-8r3p-jmp9 — Users could call vMCP tools that an administrator had not granted them (published 2026-12-09)](https://github.com/obot-platform/obot/security/advisories/GHSA-j4vr-8r3p-jmp9)
- [obot-platform/obot release v0.29.0 (published 2026-12-04)](https://github.com/obot-platform/obot/releases/tag/v0.29.0)
- [Obot documentation, MCP Gateway: vMCP overview; Shared and personal vMCPs (version v0.30.0)](https://docs.obot.ai/concepts/mcp-gateway/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
