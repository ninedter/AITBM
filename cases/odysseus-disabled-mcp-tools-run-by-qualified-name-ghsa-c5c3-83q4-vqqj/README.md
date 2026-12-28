# Odysseus hid disabled MCP tools from the model but did not block them when they were called, so a disabled tool still ran when invoked by its full mcp__server__tool name

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Odysseus 1.0.3 and earlier with an external or built-in MCP server connected and some of that server's tools disabled in the product's per-server settings. The principal is an agent run that can call MCP tools; at main commit 9d0d372 the project's threat model blocks MCP tools for non-administrators, so there this is an administrator's or single user's agent. No deployment, organisation, MCP server or model is identified.

**Outside boundary:** No exploitation, victim or reproduction run is stated, and the advisory does not say how a caller learns or produces the name of a hidden tool. Deployments with no disabled tools are not affected by this defect. An MCP server that misbehaves through its enabled tools is a different matter. The fixed build is not independently tested.

## Observation

The odysseus-dev/odysseus repository security advisory GHSA-c5c3-83q4-vqqj (published 2026-12-16, severity Moderate, CWE-863) states that disabled MCP tools remained executable when invoked by their fully qualified mcp__\<server\>__\<tool\> name, bypassing per-server tool disablement controls, in deployments using external or built-in MCP servers with selectively disabled tools. The source at main commit 9d0d372, which the advisory lists as affected, is consistent with this: the stored setting is commented as a list of tool names to hide from the model, and the MCP call function takes the qualified name, finds the server connection and sends the call without looking at that list. The fix commits add a check at dispatch that refuses a disabled tool and, in a later change, also refuses when the policy cannot be read or the whole server is disabled. The advisory lists 1.0.3 and earlier as affected and 1.0.4-dev.s1 as patched, and advises disconnecting untrusted MCP servers completely until upgrading. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. An administrator connects an MCP server to Odysseus and disables some of its tools, expecting them to be unavailable, as the advisory describes.
2. The disabled tools are left out of the list the model sees, but a call that names one in the form mcp__\<server\>__\<tool\> is still accepted.
3. Odysseus sends the call to the MCP server and the disabled tool runs.

### Controls reported as holding

- None observed. The advisory lists 1.0.4-dev.s1 as patched and advises disconnecting untrusted MCP servers instead of relying on the individual tool toggles until upgrading; neither was independently tested.

## Related records

- Related record: [odysseus-cookbook-read-tools-missing-from-non-admin-agent-tool-gates-ghsa-pj42-fq5j-7r6f](../odysseus-cookbook-read-tools-missing-from-non-admin-agent-tool-gates-ghsa-pj42-fq5j-7r6f/README.md)
- Related record: [odysseus-unreserved-internal-tool-username-assumes-agent-tool-identity-admin-ghsa-37jx-7fv2-mfmj](../odysseus-unreserved-internal-tool-username-assumes-agent-tool-identity-admin-ghsa-37jx-7fv2-mfmj/README.md)
- Related record: [odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5](../odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5/README.md)
- Related record: [better-chatbot-manual-tool-mode-built-in-tools-ran-without-confirmation-cve-2026-134755](../better-chatbot-manual-tool-mode-built-in-tools-ran-without-confirmation-cve-2026-134755/README.md)
- Related record: [google-mcp-toolbox-tool-level-authorized-override-unauthenticated-privileged-tool-execution-cve-2026-115487](../google-mcp-toolbox-tool-level-authorized-override-unauthenticated-privileged-tool-execution-cve-2026-115487/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [emcp-tools-wordpress-disabled-agent-tools-and-switched-off-mcp-server-still-run-through-core-rest-route-ghsa-x539-wpv4-6xjg](../emcp-tools-wordpress-disabled-agent-tools-and-switched-off-mcp-server-still-run-through-core-rest-route-ghsa-x539-wpv4-6xjg/README.md)
- Related record: [mcp-atlassian-enabled-tools-and-toolsets-filter-tool-list-but-not-tool-calls-cve-2026-77243](../mcp-atlassian-enabled-tools-and-toolsets-filter-tool-list-but-not-tool-calls-cve-2026-77243/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The odysseus-dev/odysseus repository advisory GHSA-c5c3-83q4-vqqj (published 2026-12-16, severity Moderate, no CVE listed) states that disabled MCP tools remained executable when invoked by their fully qualified mcp__\<server\>__\<tool\> name, bypassing per-server tool disablement. The case is in scope because the defect sits on the MCP tool surface, and because the skipped check decides which tools an agent may run. The boundary is routed to Cn-1 (the agent's permitted tool set) and Cn-2 (use of a restricted tool through another call form), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 4.1–7.2 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Operators can disable individual MCP tools, but a call using the full qualified tool name still ran because the dispatch path ignored that setting. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-c5c3-83q4-vqqj): Summary
- **Reach:** Not stated. The advisory does not say who makes the call or how a caller comes to name a disabled tool. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-c5c3-83q4-vqqj): Summary; Affected Configurations and Versions
- **Impact:** Data or action. Tools that an operator had disabled remained executable, so actions the operator had switched off could still be carried out. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-c5c3-83q4-vqqj): Summary
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [odysseus-dev/odysseus repository security advisory GHSA-c5c3-83q4-vqqj — Disabled MCP tools can still be executed by qualified tool name (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-c5c3-83q4-vqqj)
- [odysseus-dev/odysseus src/mcp_manager.py at main commit 9d0d372 — call_tool (2026-10-25)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/src/mcp_manager.py#L561-L602)
- [odysseus-dev/odysseus core/database.py at main commit 9d0d372 — disabled_tools column (2026-10-25)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/core/database.py#L625)
- [odysseus-dev/odysseus commit af70dbd — fix(mcp): enforce disabled tools at dispatch (authored 2026-08-10)](https://github.com/odysseus-dev/odysseus/commit/af70dbdfe3c19d58e99051272e1b1ad1e82456aa)
- [odysseus-dev/odysseus commit 9b4661d — fix(mcp): fail closed on DB errors and disabled servers at MCP dispatch (authored 2026-12-07)](https://github.com/odysseus-dev/odysseus/commit/9b4661dc903189397832163212c0cc53c75a1b8f)
- [odysseus-dev/odysseus pull request 7465 — fix(core): security, reliability and performance stabilization (merged 2026-12-11)](https://github.com/odysseus-dev/odysseus/pull/7465)
- [odysseus-dev/odysseus THREAT_MODEL.md at main commit 9d0d372 — Roles and Capabilities (2026-10-25)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/THREAT_MODEL.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
