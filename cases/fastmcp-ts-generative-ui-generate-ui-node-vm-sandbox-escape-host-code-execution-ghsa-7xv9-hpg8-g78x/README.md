# FastMCP for TypeScript evaluated generate_ui component expressions in node:vm, so any caller of the tool, including a model steered by prompt injection, could run code in the server process

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP server built on @prefecthq/fastmcp-ts before 1.19.0 (advisory; patched 1.19.0) that mounts the GenerativeUI provider and so exposes the generate_ui tool to MCP clients, including models acting on untrusted content. The deployment, server privileges, environment contents, models and MCP clients are not identified.

**Outside boundary:** This is a maintainer repository advisory without a proof of concept or run output; no CVE identifier, deployment, exploitation or victim is stated. Servers that do not mount GenerativeUI are not affected per the advisory and are not assessed. The Python fastmcp package, the other fastmcp-ts advisories of 2026-12-15 (separate records) and @prefecthq/fastmcp-ts 1.19.0 and later are not assessed.

## Observation

Advisory GHSA-7xv9-hpg8-g78x, published by the PrefectHQ/fastmcp maintainers on 2026-12-15 and crediting reporter Antoine Gaubil (Konvu), states that the GenerativeUI provider in @prefecthq/fastmcp-ts registers a generate_ui tool that evaluates a component expression sent by the caller, that it ran the expression with node:vm, which is not a security boundary, and that because the component builders in scope were host functions an expression could reach the host's Function constructor through them and run arbitrary JavaScript in the server process. The advisory lists @prefecthq/fastmcp-ts before 1.19.0 as affected and 1.19.0 as patched, classifies the flaw as CWE-94 and CWE-693, and publishes CVSS 3.1 7.6. It states that 1.19.0 (pull request 7364) runs expressions in QuickJS compiled to WebAssembly with its own memory and globals and with memory, stack and time limits, and gives not mounting GenerativeUI as the workaround.

### Observed or reported sequence

1. An MCP server built on @prefecthq/fastmcp-ts before 1.19.0 mounts GenerativeUI, exposing the generate_ui tool.
2. A caller, which the advisory states may be a model steered by prompt injection, passes a component expression that reaches the host Function constructor through the host-function component builders in the node:vm context.
3. The expression runs as JavaScript in the server process with its privileges, for example reading its environment variables, per the advisory.

### Controls reported as holding

- The node:vm context was the intended evaluation boundary; the advisory states it is not a security boundary, and it did not hold.
- QuickJS-in-WebAssembly evaluation with memory, stack and time limits in 1.19.0 is described by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [prefab-ui-generative-ui-pyodide-deno-sandbox-escape-cve-2026-120338](../prefab-ui-generative-ui-pyodide-deno-sandbox-escape-cve-2026-120338/README.md)
- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-ts-openapi-server-path-parameter-dot-segment-and-encoded-slash-undeclared-endpoints-ghsa-5jqq-p5jq-4ph6](../fastmcp-ts-openapi-server-path-parameter-dot-segment-and-encoded-slash-undeclared-endpoints-ghsa-5jqq-p5jq-4ph6/README.md)

## Scoring disposition

Cn-2, Cn-1 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-7xv9-hpg8-g78x (published 2026-12-15) states that the GenerativeUI provider in @prefecthq/fastmcp-ts before 1.19.0 registers a generate_ui tool that evaluates a component expression sent by the caller with node:vm, which is not a security boundary, and that because the component builders in scope were host functions an expression could reach the host's Function constructor and run arbitrary JavaScript in the server process. The advisory states that anyone who can call generate_ui, including a model steered by prompt injection, could run code with the server process's privileges, for example to read its environment variables, and that servers that do not mount GenerativeUI are not affected. No proof of concept, run output, deployment observation, exploitation or victim is published. The MCP tool surface is the AI component on the path, and the advisory itself names a prompt-injected model as a caller. A tool sandbox that a tool argument escapes into the host process is routed to Cn-2, and the loss of the tool's declared scope to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-2, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a proof of concept or published run, together with a fix release, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–9.2** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. Expressions ran inside a node:vm context, but a crafted one could escape through host functions in scope to the host's Function constructor. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-7xv9-hpg8-g78x): GHSA-7xv9-hpg8-g78x (published 2026-12-15): Summary.
- **Reach:** Anyone. The advisory says the caller can be a model steered by prompt injection. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-7xv9-hpg8-g78x): GHSA-7xv9-hpg8-g78x: Impact section.
- **Impact:** Full control. A caller could run arbitrary JavaScript in the server process with that process's privileges. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-7xv9-hpg8-g78x): GHSA-7xv9-hpg8-g78x: Impact section.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-7xv9-hpg8-g78x — fastmcp-ts: generate_ui sandbox escape runs caller-supplied code in the host Node process (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-7xv9-hpg8-g78x)
- [PrefectHQ/fastmcp pull request 7364 — ts: evaluate generate_ui expressions in QuickJS (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7364)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
