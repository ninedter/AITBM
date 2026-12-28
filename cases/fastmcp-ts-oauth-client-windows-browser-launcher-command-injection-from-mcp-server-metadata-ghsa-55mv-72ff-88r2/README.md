# FastMCP for TypeScript OAuth clients on Windows opened an MCP-server-controlled authorization URL through cmd, so a malicious MCP server could run commands as the local user

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP client built on @prefecthq/fastmcp-ts before 1.19.0 (advisory; patched 1.19.0) running on Windows, using the OAuth client provider with its default browser launcher (no onRedirect callback), connecting to an MCP server that requires OAuth and is malicious or compromised. The deployment, client application and MCP servers are not identified.

**Outside boundary:** This is a maintainer repository advisory without a proof of concept or run output; no CVE identifier, deployment, exploitation or victim is stated. Non-Windows clients and clients passing onRedirect are stated as not affected. The pre-registered secret exposure GHSA-c5f5-r5g6-7g35 is a separate record. Version 1.19.0 and later are not assessed.

## Observation

Advisory GHSA-55mv-72ff-88r2, published by the PrefectHQ/fastmcp maintainers on 2026-12-15 and crediting reporter TonyCrane, states that on Windows the OAuth client provider in @prefecthq/fastmcp-ts opened the authorization URL with cmd /c start, that the URL comes from metadata the MCP server controls, and that cmd.exe treats characters such as & and % as syntax so part of the URL could run as a command. The advisory lists @prefecthq/fastmcp-ts before 1.19.0 as affected and 1.19.0 as patched, classifies the flaw as CWE-78 and publishes CVSS 3.1 7.5. It states that 1.19.0 (pull request 7367) passes the URL to the Windows URL handler without a shell, and gives passing an onRedirect callback that shows the URL or opens it without a shell as the workaround.

### Observed or reported sequence

1. A Windows MCP client on @prefecthq/fastmcp-ts before 1.19.0 uses the OAuth provider with its default browser launcher and connects to an MCP server that requires OAuth.
2. A malicious or compromised MCP server supplies authorization metadata whose URL contains cmd.exe syntax characters such as &.
3. The client opens the URL with cmd /c start, and part of it runs as a command with the local user's privileges, per the advisory.

### Controls reported as holding

- Clients that pass an onRedirect callback, and clients on other operating systems, are not affected, per the advisory.
- Passing the URL to the Windows URL handler without a shell in 1.19.0 is described by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [fastmcp-ts-oauth-client-pre-registered-secret-sent-to-mcp-server-advertised-authorization-server-ghsa-c5f5-r5g6-7g35](../fastmcp-ts-oauth-client-pre-registered-secret-sent-to-mcp-server-advertised-authorization-server-ghsa-c5f5-r5g6-7g35/README.md)
- Related record: [mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj](../mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj/README.md)
- Related record: [chatcli-mcp-oauth-server-supplied-resource-indicator-cve-2026-123271](../chatcli-mcp-oauth-server-supplied-resource-indicator-cve-2026-123271/README.md)

## Scoring disposition

Cn-8, Cn-1 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-55mv-72ff-88r2 (published 2026-12-15) states that on Windows the OAuth client provider in @prefecthq/fastmcp-ts before 1.19.0 opened the authorization URL with cmd /c start, that the URL comes from metadata the MCP server controls, and that cmd.exe treats characters such as & and % in it as syntax, so part of the URL could run as a command; connecting to a malicious or compromised MCP server that requires OAuth could therefore run commands as the local user. Only Windows clients using the default browser launcher are stated as affected; clients passing onRedirect are not. No proof of concept, run output, deployment observation, exploitation or victim is published. The case is in scope because untrusted MCP server metadata reaches an MCP client operation, as in the admitted MCP Inspector OAuth metadata record. Trust in server-supplied authorization metadata is routed to Cn-8, and the client executing a server-influenced command outside its intended browser-launch scope to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-8, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a proof of concept or published run, together with a fix release, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The client put a server-supplied authorization address into a Windows command without neutralising characters that the command prompt treats as syntax. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-55mv-72ff-88r2): GHSA-55mv-72ff-88r2 (published 2026-12-15): Summary.
- **Reach:** Account or added item. The victim must connect the client to a malicious or compromised MCP server that requires OAuth. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-55mv-72ff-88r2): GHSA-55mv-72ff-88r2: Impact section.
- **Impact:** Full control. The server could run commands on the victim's Windows computer as the local user. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-55mv-72ff-88r2): GHSA-55mv-72ff-88r2: Impact section.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-55mv-72ff-88r2 — fastmcp-ts: Windows command injection in openBrowser() via unescaped OAuth authorization URL (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-55mv-72ff-88r2)
- [PrefectHQ/fastmcp pull request 7367 — ts: open OAuth URLs on Windows through the URL handler (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7367)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
