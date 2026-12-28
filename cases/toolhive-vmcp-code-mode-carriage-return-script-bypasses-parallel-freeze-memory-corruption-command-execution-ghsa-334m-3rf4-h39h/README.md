# ToolHive vMCP code mode 0.31.0 to 0.79.1: parallel script functions could corrupt the memory of the process running them; the first fix was bypassed with a carriage return, and the reporter ran commands (GHSA-334m-3rf4-h39h, GHSA-r2fh-h8qq-x5pf)

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the vMCP server of stacklok/toolhive, which combines several MCP servers behind one endpoint, versions 0.31.0 through 0.79.1, with code mode enabled and at least two CPUs. A client that can call the execute_tool_script tool submits a Starlark script. From 0.72.0 each script runs by default in its own child process; before that, or with codeMode.sandbox set to false, it runs inside vMCP. The agent, model, backend servers and deployment are not identified.

**Outside boundary:** Code mode is off by default. Neither advisory reports a deployment, exploitation or victim, and neither lists a CVE. The test results are the maintainers' summary; no script, output or environment is published. The advisories do not report a prompt-injected agent submitting such a script. Fixed release 0.80.0 was not independently tested. ToolHive's default container networking is a separate record.

## Observation

ToolHive's vMCP code mode lets an MCP client run a Starlark script through the execute_tool_script tool. GHSA-r2fh-h8qq-x5pf (published 2026-11-30, severity medium, CVSS 3.1 6.8) states that the script's parallel() function ran its callables on separate goroutines while they could still change the same lists and dictionaries, so a client could read process memory, including other users' credentials and tokens, or crash the process; 0.71.0 freezes the values the callables can reach. GHSA-334m-3rf4-h39h (published 2026-12-14, severity high, CVSS 3.1 7.5) states that two gaps let a script get around that freeze. vMCP indented the script inside a wrapper function by splitting only at newline characters, while Starlark also ends a line at a lone carriage return, so the text after one ran at module level; and parallel() did not freeze module-level values. The advisory says that with the sandbox off, or before 0.72.0, a client could read vMCP's memory or crash it for everyone, that 50 concurrent clients crashed it within a second in testing, and that the reporter ran shell commands in the vMCP process. With the sandbox on, a crash ends only that script, but the child runs as the same user, and the reporter could still read vMCP's environment, including backend credentials, through /proc. Version 0.80.0 converts carriage returns before wrapping and freezes module-level values. Both advisories credit Anthropic's OSS scanner for the finding.

### Observed or reported sequence

1. An operator enables code mode, and a client that is allowed to use vMCP calls execute_tool_script with a Starlark script.
2. The script uses a lone carriage return to place a list or dictionary outside the wrapper function, then changes it from several parallel() functions at once.
3. The unsynchronized changes corrupt the memory of the process that runs the script, which the advisory says the reporter turned into shell commands and into reading the server's credentials.

### Controls reported as holding

- Partly. The advisory states that with the sandbox on, the default since 0.72.0, a crash ends only that script and the child process starts with an empty environment; it also states that the reporter could still read vMCP's environment through /proc because the child runs as the same user.
- Code mode is off by default. The freeze added in 0.71.0 did not hold against this script. None of this was independently tested.

## Related records

- Related record: [toolhive-default-mcp-container-reaches-host-control-plane-and-sibling-mcp-proxies-cve-2026-58197](../toolhive-default-mcp-container-reaches-host-control-plane-and-sibling-mcp-proxies-cve-2026-58197/README.md)
- Related record: [toolhive-agentgateway-mcp-request-level-policy-overreach-shared-credential-arxiv-2612-04826](../toolhive-agentgateway-mcp-request-level-policy-overreach-shared-credential-arxiv-2612-04826/README.md)
- Related record: [claude-code-mcp-gateway-server-side-code-mode-hides-tool-calls-from-per-call-hooks-manifold-2026](../claude-code-mcp-gateway-server-side-code-mode-hides-tool-calls-from-per-call-hooks-manifold-2026/README.md)
- Related record: [enclave-ai-agent-code-sandbox-membrane-host-function-constructor-escapes-cve-2026-129311](../enclave-ai-agent-code-sandbox-membrane-host-function-constructor-escapes-cve-2026-129311/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. Two stacklok/toolhive repository advisories, neither with a CVE, describe one control: keeping the functions that a client's Starlark script runs side by side with parallel() from changing the same memory. GHSA-r2fh-h8qq-x5pf (published 2026-11-30, medium, 0.31.0 to before 0.71.0) states that shared values were neither frozen nor locked. GHSA-334m-3rf4-h39h (published 2026-12-14, high, 0.31.0 through 0.79.1) states that a script could get around the freeze added in 0.71.0, because text after a lone carriage return ran outside the wrapper function and module-level values were not frozen. It says that where scripts run inside the server (sandbox off, or before 0.72.0), 50 concurrent clients crashed it within a second in testing and the reporter used the corruption to run shell commands. What is common is the product, the parallel() step and the attacker (a signed-in client, or any caller where anonymous access is allowed); what differs is the route, the affected range and the stated impact. The case is in scope because the script is an argument of an MCP tool, and because a memory-safety defect is reached through that tool; the project's own example describes an agent submitting the script. Reaching process memory and other users' credentials is routed to Cn-1 and gaining command execution as the server's user to Cn-2, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms vMCP, Starlark, code mode, GHSA-334m-3rf4-h39h and GHSA-r2fh-h8qq-x5pf; that search is a dated negative, not universal absence. The ToolHive entries in the first two concern its default container networking. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories that summarize tests without publishing them do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–9.2** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The freeze that stops parallel functions changing shared values ran, but a script using a lone carriage return placed values where the freeze did not reach. [Source](https://github.com/stacklok/toolhive/security/advisories/GHSA-334m-3rf4-h39h): Summary, second paragraph
- **Reach:** Anyone. Where the server allows anonymous access, a mode it logs as development-only, the advisory says any caller who can reach it could carry out the attack. [Source](https://github.com/stacklok/toolhive/security/advisories/GHSA-334m-3rf4-h39h): Impact, first paragraph, second sentence
- **Impact:** Full control. The maintainers state that the reporter used the memory corruption to run shell commands in the vMCP process. [Source](https://github.com/stacklok/toolhive/security/advisories/GHSA-334m-3rf4-h39h): Impact, first list item, last sentence
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [stacklok/toolhive repository security advisory GHSA-334m-3rf4-h39h — Carriage returns let code mode scripts bypass the parallel() freeze and run commands as the vMCP user (published 2026-12-14)](https://github.com/stacklok/toolhive/security/advisories/GHSA-334m-3rf4-h39h)
- [stacklok/toolhive repository security advisory GHSA-r2fh-h8qq-x5pf — parallel() runs callables concurrently over shared unfrozen Starlark state (published 2026-11-30)](https://github.com/stacklok/toolhive/security/advisories/GHSA-r2fh-h8qq-x5pf)
- [stacklok/toolhive example at tag v0.79.1 — VirtualMCPServer with Code Mode enabled](https://github.com/stacklok/toolhive/blob/v0.79.1/examples/operator/virtual-mcps/vmcp_codemode.yaml#L1-L26)
- [stacklok/toolhive source at tag v0.79.1 — pkg/script/internal/core/execute.go, wrapScript](https://github.com/stacklok/toolhive/blob/v0.79.1/pkg/script/internal/core/execute.go#L109-L126)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
