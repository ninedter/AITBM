# AG2 let a tool caller pass an argument named after a tool's internal dependency, which replaced the permission check that dependency was meant to run, so a refused action went through

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an AG2 application (pip ag2 1.0.0 to 1.4.0 as listed) with a tool whose authorization check is a Depends() dependency or an Inject() value that is neither set nor given a default, where the tool's arguments come from a remote MCP client, an A2UI action, an agent using the ACP tool gateway, or the model. The reproduction used ag2 1.4.0 with a delete_user tool written for the test. No deployment, model or organisation is identified.

**Outside boundary:** No affected deployment, exploitation or victim is reported. The A2UI, ACP, A2A and NLIP paths were identified from code and not run, and the MCP run used an in-process transport, not a network connection. Tools that do not rely on Depends() or an unset Inject() for authorization, and AG2's built-in injected tools, which set defaults, are stated as not exploitable. The advisory lists no patched version and does not say whether releases after 1.4.0 are affected. Release 1.4.1 (2026-12-06) contains commit 6f2b66c, which rejects tool arguments named after a dependency; the release was not independently tested. Other AG2 advisories are separate records.

## Observation

The ag2ai/ag2 repository security advisory GHSA-9p5p-q9fm-9652 (published 2026-12-07, severity high, CWE-639 and CWE-862, no CVE listed) states that AG2 merges a tool call's arguments into its dependency resolver without filtering, and that the resolver computes a dependency only when no argument with its name is present. A caller who adds that name therefore supplies the value, and the dependency's code does not run. The same applies to nested dependencies, so a caller can set inputs such as a tenant or role that a dependency would otherwise compute. The published tool schema leaves dependency parameters out but does not forbid extra keys, so MCP validation lets the added argument pass; the ACP tool gateway validates nothing. The advisory notes that AG2's documentation presents Depends() as a gatekeeper for authentication and permission checks. In the reporter's test on ag2 1.4.0, a delete_user tool with a Depends() permission check refused the call with only a user ID, but deleted the user when the call also contained auth set to null. The same happened from a remote MCP client using mcp 2.3.0 over an in-process transport. The advisory also names A2UI clicks, the ACP gateway and a remote delegate's model selecting a client-side tool over A2A or NLIP as paths to the same code; these were not run. It says that AG2's streamable-HTTP MCP server is unauthenticated by default. It states that the approval_required middleware decides on the tool name and is not affected, and recommends it, or an Inject() value that is always set, until arguments that match dependency names are rejected. The affected versions are listed as 1.0.0 to 1.4.0, and no patched version is listed as of 2026-12-24.

### Observed or reported sequence

1. A developer protects an AG2 tool with a Depends() permission check, as the framework's documentation suggests, and exposes the tool to callers, for example over MCP.
2. A caller invokes the tool and adds an argument with the same name as the dependency parameter; the published schema does not list the name but does not reject it.
3. AG2 merges the argument into the dependency resolver, which finds a value already present and does not run the check.
4. The tool performs the protected action with the caller's arguments, as delete_user did in the reporter's test.

### Controls reported as holding

- Without the added argument the permission check ran and refused the call on both tested paths.
- The advisory states that the approval_required middleware is unaffected because it decides on the tool name, and that AG2's built-in injected tools set defaults and are not exploitable; no test of either statement is published.

## Related records

- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [ag-ui-adk-agents-state-route-skips-endpoint-auth-dependencies-session-history-cve-2026-145258](../ag-ui-adk-agents-state-route-skips-endpoint-auth-dependencies-session-history-cve-2026-145258/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [ag2-a2a-nlip-remote-peer-overrides-and-reads-scoped-context-variables-ghsa-qx72-7w9p-9qrf](../ag2-a2a-nlip-remote-peer-overrides-and-reads-scoped-context-variables-ghsa-qx72-7w9p-9qrf/README.md)
- Related record: [ag2-event-log-resume-imports-module-named-in-model-writable-conversation-log-code-execution-ghsa-34v4-p4jg-836w](../ag2-event-log-resume-imports-module-named-in-model-writable-conversation-log-code-execution-ghsa-34v4-p4jg-836w/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The AG2 maintainers' repository advisory GHSA-9p5p-q9fm-9652 (published 2026-12-07, severity high, no CVE listed), written from a reporter's report, states that a caller who supplies a tool's arguments can skip an in-tool Depends() or unset Inject() dependency by passing an argument with that parameter's name. When the dependency is the tool's authorization check, the check does not run and the tool executes. On ag2 1.4.0 the reporter showed this on the agent path and with a remote MCP client over an in-process transport. The case is in scope because the skipped check gates tool execution, and because the bypass arrives through MCP tool arguments. Bypass of an authorization check is routed to Cn-2, and tool use outside the caller's permissions to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's reproduction does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. A permission check written as a dependency refused the normal call, but it did not run at all when the caller supplied an argument with the dependency's name. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-9p5p-q9fm-9652): Details; Proof of concept, 'Agent path'
- **Reach:** Anyone. A remote MCP client can supply the argument, and the advisory says the framework's HTTP server for MCP is unauthenticated by default. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-9p5p-q9fm-9652): Impact, paragraph beginning 'Reproduced at runtime'
- **Impact:** Data or action. In the test the protected delete_user tool deleted a user after the permission check was skipped, on the agent path and from an MCP client. [Source](https://github.com/ag2ai/ag2/security/advisories/GHSA-9p5p-q9fm-9652): Proof of concept, 'Agent path' and 'Remote MCP client'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ag2ai/ag2 repository security advisory GHSA-9p5p-q9fm-9652 — tool-call arguments can skip Depends()/Inject() dependency gates (published 2026-12-07)](https://github.com/ag2ai/ag2/security/advisories/GHSA-9p5p-q9fm-9652)
- [ag2ai/ag2 commit 6f2b66c — fix that keeps tool arguments separate from injected dependencies (2026-12-06)](https://github.com/ag2ai/ag2/commit/6f2b66c68b626cabc80723346c84c6f8dff1c225)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
