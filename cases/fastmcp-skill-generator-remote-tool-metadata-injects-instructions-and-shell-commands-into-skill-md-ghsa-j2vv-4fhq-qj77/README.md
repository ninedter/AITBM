# FastMCP's skill generator copied a remote MCP server's tool names and descriptions into SKILL.md as instructions and shell examples, so a malicious server could plant commands for the agent that loads the skill

**Date:** 2026-12-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a user runs FastMCP's generate-cli command against a remote MCP server controlled by someone else, on fastmcp 3.0.0 to before 3.4.12 or 4.0.0a1 to before 4.2.1, or fastmcp-slim 3.3.0b1 to before 3.4.12 or 4.0.0a1 to before 4.2.1, and an agent or the user then loads or follows the generated SKILL.md. The agent, model and MCP server are not identified.

**Outside boundary:** No CVE, deployment, exploitation or victim is stated. The proof of concept calls the generator function on a locally built tool object and checks the resulting text; no remote server, agent or command execution was part of it. Command execution, credential disclosure and unauthorized tool use are stated as possible impacts when a skill is loaded or followed. The generated Python command-line script is not described as affected. The fixed releases were not independently tested. Other FastMCP advisories are separate records.

## Observation

The PrefectHQ/fastmcp repository advisory GHSA-j2vv-4fhq-qj77 (published 2026-12-02, CWE-74 and CWE-77, severity moderate, CVSS 3.1 6.8) states that FastMCP's skill generator turns remote MCP metadata into trusted agent instructions and executable shell examples, so a malicious endpoint can inject both. FastMCP 4.1.0 inserted the tool name and description into Markdown and the tool name into a fenced Bash example without escaping or quoting. The code at v4.1.0 shows that the generate-cli command writes SKILL.md next to the generated script unless --no-skill is passed. The proof of concept builds a skill from a tool whose name contains a shell separator, a closing code fence, an instruction and a second Bash block, and reports that the output on 4.1.0 contained the injected command block; it does not run the marker command. The advisory says that when the skill is loaded or followed, the remote server can act with the local user's or agent's authority. It lists fastmcp and fastmcp-slim 3.4.12 and 4.2.1 as patched, states that the generated file now shell-quotes the tool name and script filename and wraps descriptions that contain code fences in an inert text block, and notes that the issue was also reported by the Microsoft MDASH audit through the GitHub Secure Open Source Fund. The v4.2.1 code returns descriptions without code fences unchanged.

### Observed or reported sequence

1. A user points FastMCP's generate-cli command at a remote MCP server that an attacker controls, whose tool name or description carries a code fence, instructions or shell syntax.
2. The generator writes that text into SKILL.md as headings, prose and a Bash example, where it looks the same as FastMCP's own instructions.
3. An agent that loads the skill, or a user who follows its examples, may act on the planted instructions or commands; the advisory states this as an impact and does not demonstrate it.

### Controls reported as holding

- None observed. The advisory reports the injected block present in the 4.1.0 output and publishes no run of an agent or approval step.
- The maintainers list 3.4.12 and 4.2.1 as patched; the quoting and fencing were read in the released code but not independently tested, and descriptions without a code fence are still copied unchanged.

## Related records

- Related record: [openhuman-mcp-tool-description-injection-cve-2026-54140](../openhuman-mcp-tool-description-injection-cve-2026-54140/README.md)
- Related record: [fastmcp-ts-oauth-client-windows-browser-launcher-command-injection-from-mcp-server-metadata-ghsa-55mv-72ff-88r2](../fastmcp-ts-oauth-client-windows-browser-launcher-command-injection-from-mcp-server-metadata-ghsa-55mv-72ff-88r2/README.md)
- Related record: [coder-agents-read-skill-file-followed-symlinks-outside-skill-directory-cve-2026-134363](../coder-agents-read-skill-file-followed-symlinks-outside-skill-directory-cve-2026-134363/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [fastmcp-client-mcp-server-schema-title-evaluated-as-code-then-selects-client-function-ghsa-gpgx-58w2-xwwf-ghsa-c2xp-w798-5c6j](../fastmcp-client-mcp-server-schema-title-evaluated-as-code-then-selects-client-function-ghsa-gpgx-58w2-xwwf-ghsa-c2xp-w798-5c6j/README.md)
- Related record: [ai-maestro-plugin-builder-repository-scan-runs-javascript-in-skill-md-front-matter-ghsa-g7qj-fhxp-6chc](../ai-maestro-plugin-builder-repository-scan-runs-javascript-in-skill-md-front-matter-ghsa-g7qj-fhxp-6chc/README.md)

## Scoring disposition

Cn-8 and Cn-9 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp repository advisory GHSA-j2vv-4fhq-qj77 (published 2026-12-02, severity moderate, CVSS 3.1 6.8, no CVE listed) states that FastMCP's skill generator placed a remote MCP server's tool name and description directly into a generated SKILL.md and its Bash example without Markdown escaping or shell quoting, so a malicious endpoint could inject agent instructions and shell commands into a file an agent later loads as trusted. The advisory publishes a proof of concept on 4.1.0 that builds a skill from a crafted tool name and finds the injected command block in the output; it inspects the text only and runs nothing. No agent loading the skill, executed command, deployment, exploitation or victim is published. The case is in scope as a skills-handling failure, because untrusted server metadata becomes the content of an agent skill file. Server metadata entering the instruction channel is routed to Cn-8, and untrusted content persisting in a skill that governs later agent behavior to Cn-9, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with an output-inspection proof of concept does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **1.3–3.3** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-8):** Skipped or mostly failed. The remote tool name and description went into the skill's Markdown and Bash example without Markdown escaping or shell quoting. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-j2vv-4fhq-qj77): Details, Root cause
- **Reach:** Account or added item. The user must run the generator against an MCP endpoint that the attacker controls, and the resulting skill must then be loaded or followed. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-j2vv-4fhq-qj77): Details, Attacker prerequisites
- **Impact:** Minor. The test on 4.1.0 showed the planted instruction and command block in the generated skill text; the advisory says the test only inspects output and does not run the command, and no agent loaded the skill. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-j2vv-4fhq-qj77): Advisory, Proof of concept ('Observed on 4.1.0 (the PoC only inspects output and does not run the synthetic marker command)') and Impact ('When the generated skill is loaded or followed ...')
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-j2vv-4fhq-qj77 — Remote tool metadata injects instructions and shell syntax into generated skills (published 2026-12-02)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-j2vv-4fhq-qj77)
- [PrefectHQ/fastmcp fastmcp_slim/fastmcp/cli/generate.py at tag v4.1.0: skill section generator and generate-cli command](https://github.com/PrefectHQ/fastmcp/blob/v4.1.0/fastmcp_slim/fastmcp/cli/generate.py)
- [PrefectHQ/fastmcp fastmcp_slim/fastmcp/cli/generate.py at tag v4.2.1: quoting and inert text block helpers](https://github.com/PrefectHQ/fastmcp/blob/v4.2.1/fastmcp_slim/fastmcp/cli/generate.py)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
