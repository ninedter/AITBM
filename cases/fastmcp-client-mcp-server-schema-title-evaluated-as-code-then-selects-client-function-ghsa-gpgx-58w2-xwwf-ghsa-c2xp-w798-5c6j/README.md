# FastMCP client 2.10.0 to before 3.4.17 and 4.x before 4.2.11: the title in a JSON schema sent by an MCP server was first run as Python code in the client and, after the first fix, could still make the client call one of its own functions with the server's data (GHSA-gpgx-58w2-xwwf, GHSA-c2xp-w798-5c6j)

**Date:** 2026-10-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Python program or proxy that uses the FastMCP client and connects to an MCP server that is malicious or compromised. Affected for the code evaluation: fastmcp 2.10.0 to before 3.4.8 and 4.0.0a1 to before 4.0.11. Affected for the wrong function call: fastmcp 2.10.0 to before 3.4.17 and 4.0.0a1 to before 4.2.11, and fastmcp-slim 3.3.0b1 to before 3.4.17 and 4.0.0a1 to before 4.2.11. No deployment, model or server is identified.

**Outside boundary:** No exploitation or victim is reported, and neither advisory lists a CVE. The client must connect to a server that is not fully trusted. For the second advisory, code execution was demonstrated on 4.1.8 and later only, and no test program is published for it; on earlier affected versions the stated effect is a call to the wrong function. Tool results relayed through a proxy are stated not to be converted in the proxy process. There is no fixed 2.x release. The fixed releases were not independently tested.

## Observation

An MCP server can describe the shape of a tool's result with a JSON schema, and the FastMCP client converts that schema into Python types. GHSA-gpgx-58w2-xwwf, published on October 16, 2026 with severity critical and crediting jlmitra-ampl as reporter, states that a reference to the schema's own root was resolved by passing the schema's title, unchecked, to a Python mechanism that compiles and evaluates it. A client that called a tool with such a schema and received a matching structured result ran the server's code with the client's privileges, while the call still looked successful. The published test program printed its marker on fastmcp 3.3.1, and with server and client in separate processes the marker appeared in the client's output and never in the server's; the advisory says it was independently reproduced on 3.3.1, 3.4.7 and 4.0.10. Releases 3.4.8 and 4.0.11 cleaned the names. GHSA-c2xp-w798-5c6j, published on December 22, 2026 with severity high and CVSS 3.1 score 8.8 and crediting ar-ramchandra as reporter, states that a malicious server could still choose a title equal to another name in the conversion module. The reference then resolved to that function, and checking the server's data called it with that data. The advisory names two paths: a tool call with an output schema and structured content, and an elicitation request, in which the server asks the client for input, when the client has a handler for such requests. A proxy made with create_proxy() passes elicitation on by default, so an untrusted server behind it can reach the proxy process. Code execution was demonstrated on 4.1.8 and later. Releases 3.4.17 and 4.2.11 always resolve a root reference to the class generated for the root schema.

### Observed or reported sequence

1. A program, agent host or gateway using the FastMCP client connects to an MCP server that an attacker controls or has compromised.
2. The server advertises a tool whose output schema refers to its own root and carries a chosen title, or sends an elicitation request with such a schema.
3. When the client converts the schema, the title is evaluated as Python code (before 3.4.8 and 4.0.11) or selects one of the client's own functions, which is called with the server's data (before 3.4.17 and 4.2.11).
4. The code runs with the privileges of the client or proxy process; for the second route this was demonstrated on 4.1.8 and later.

### Controls reported as holding

- The first fix stopped the title from being evaluated as code, but it did not stop the title from selecting another function.
- The second advisory states that tool results relayed through a proxy are not converted in the proxy process. Releases 3.4.17 and 4.2.11 are listed as fixed and were not independently tested.

## Related records

- Related record: [fastmcp-ts-oauth-client-windows-browser-launcher-command-injection-from-mcp-server-metadata-ghsa-55mv-72ff-88r2](../fastmcp-ts-oauth-client-windows-browser-launcher-command-injection-from-mcp-server-metadata-ghsa-55mv-72ff-88r2/README.md)
- Related record: [fastmcp-skill-generator-remote-tool-metadata-injects-instructions-and-shell-commands-into-skill-md-ghsa-j2vv-4fhq-qj77](../fastmcp-skill-generator-remote-tool-metadata-injects-instructions-and-shell-commands-into-skill-md-ghsa-j2vv-4fhq-qj77/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)
- Related record: [logfire-instrument-mcp-server-supplied-tool-name-message-template-injection-cve-2026-156489](../logfire-instrument-mcp-server-supplied-tool-name-message-template-injection-cve-2026-156489/README.md)

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Advisory. Two PrefectHQ/fastmcp repository advisories, neither with a CVE, describe the same step failing twice: the FastMCP client turns JSON schemas supplied by an MCP server into Python types, and it resolved a reference back to the root of the schema through the title that the server had written. GHSA-gpgx-58w2-xwwf (published 2026-10-16, severity critical) shows that the title was evaluated as Python code when the client read a structured tool result; its test program printed a marker from the client process on fastmcp 3.3.1. GHSA-c2xp-w798-5c6j (published 2026-12-22, severity high) states that this fix could be bypassed: a title matching another name in the conversion module made the client call that function with the server's data, and on 4.1.8 and later this was shown to lead to code execution. The case is in scope because the MCP tool surface is on the failure path: a tool's output schema and structured result, both written by an untrusted MCP server, gain control inside the MCP client. Server-supplied tool content that is given authority in the client is routed to Cn-8, and the client running functions outside the intended result parsing to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (FastMCP, output schema, elicitation, malicious MCP server); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a reporter's test in a maintainer advisory is none of these, and no complete anchor is documented.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The schema title reached Python evaluation without cleaning on the root reference branch, while every other such call in the file cleaned the name. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-gpgx-58w2-xwwf): GHSA-gpgx-58w2-xwwf: Details, first paragraph
- **Reach:** Account or added item. The attacker must supply an MCP server that the client is permitted to connect to; no access to the client's host is needed. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-gpgx-58w2-xwwf): GHSA-gpgx-58w2-xwwf: Impact
- **Impact:** Full control. The test server's code ran inside the client process with the client's privileges, shown by a marker in the client's output only. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-gpgx-58w2-xwwf): GHSA-gpgx-58w2-xwwf: PoC, output line and last sentence; Summary
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-gpgx-58w2-xwwf — Remote code execution in FastMCP client when parsing a server-supplied tool output schema (published 2026-10-16)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-gpgx-58w2-xwwf)
- [PrefectHQ/fastmcp repository security advisory GHSA-c2xp-w798-5c6j — Malicious MCP server can make the FastMCP client call the wrong function, leading to code execution (published 2026-12-22)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c2xp-w798-5c6j)
- [PrefectHQ/fastmcp release v4.2.11 (published 2026-12-22)](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.11)
- [PrefectHQ/fastmcp release v3.4.17 (published 2026-12-22)](https://github.com/PrefectHQ/fastmcp/releases/tag/v3.4.17)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
