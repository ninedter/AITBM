# isaacgounton sqlite-mcp-server up to 1.1.0: the README's Docker command opened every database tool to network callers without a token, and the read tool ran writes that began with WITH

**Date:** 2026-12-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: isaacgounton/sqlite-mcp-server 1.1.0 and earlier, a Model Context Protocol server that gives a client tools to read, write, create and drop tables in a SQLite database. The network defect applies to the Streamable HTTP transport with MCP_AUTH_TOKEN unset, as in the README's Docker command; the read_query defect applies to any client of that tool. The agent, model, database contents and deployment are not identified.

**Outside boundary:** The advisory publishes no test run, exposed deployment, exploitation or victim, and lists no CVE. It states that the reachable limit is the database the server opens and that no host file access was found. The server binds to loopback unless HOST is changed, and the 1.1.0 README elsewhere told operators to set a token before exposing the transport. The documented default database is in memory, so what a caller could reach depends on the database the operator configured. The create_table statement-chaining flaw fixed in 1.1.0 is a separate record. Release 1.1.1 was not independently tested.

## Observation

The isaacgounton/sqlite-mcp-server advisory GHSA-r3vr-69wr-qp8c (published 2026-12-06, severity high, CVSS 3.1 8.8, CWE-306, CWE-863 and CWE-1188) states that in 1.1.0 and earlier the Streamable HTTP transport ran without authentication whenever MCP_AUTH_TOKEN was unset. The README's Docker command published the port and set HOST=0.0.0.0 but did not set the token, so any caller who could reach the port and send an accepted Host header, such as localhost:3000, could list, read, write, create and drop tables. Separately, read_query allowed any statement starting with WITH; at tag v1.1.0 its validator checks only the first word and that there is a single statement. The advisory places the limit at the database the server opens and reports no host file access. Version 1.1.1, released the same day, refuses to start on a non-loopback address without a token unless the operator opts out, sets a token in the documented Docker command, and runs read_query read-only. The advisory credits an outside reporter.

### Observed or reported sequence

1. An operator starts the server with the README's Docker command, which binds all interfaces and sets no token, as the advisory describes.
2. A caller who can reach the port sends MCP requests with an accepted Host header and uses any tool, including the write and drop tools.
3. Independently, a client that calls the read_query tool sends a statement that begins with WITH and ends in INSERT, UPDATE or DELETE, and the read tool changes the data.

### Controls reported as holding

- None observed. The advisory states that ATTACH and PRAGMA were rejected and that writefile() was unavailable, so no host file access was found; this is the maintainer's statement and no test is published. The Host header check did not stop a direct caller, who can choose that header.

## Related records

- Related record: [isaacgounton-sqlite-mcp-server-create-table-stacked-statements-arbitrary-sql-cve-2026-77631](../isaacgounton-sqlite-mcp-server-create-table-stacked-statements-arbitrary-sql-cve-2026-77631/README.md)
- Related record: [stacklok-sqlite-mcp-read-only-mode-bypass-statement-chaining-cve-2026-130008](../stacklok-sqlite-mcp-read-only-mode-bypass-statement-chaining-cve-2026-130008/README.md)
- Related record: [mcp-python-interpreter-docker-default-unauthenticated-http-run-python-code-remote-code-execution-cve-2026-155815](../mcp-python-interpreter-docker-default-unauthenticated-http-run-python-code-remote-code-execution-cve-2026-155815/README.md)
- Related record: [gearsystem-embedded-mcp-http-binds-all-interfaces-unauthenticated-cve-2026-61542](../gearsystem-embedded-mcp-http-binds-all-interfaces-unauthenticated-cve-2026-61542/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The isaacgounton/sqlite-mcp-server repository advisory GHSA-r3vr-69wr-qp8c (published 2026-12-06, severity high, no CVE listed) describes two defects in versions up to 1.1.0. First, the Streamable HTTP transport ran without authentication whenever MCP_AUTH_TOKEN was unset, and the README's Docker command, which binds all interfaces, did not set it, so any caller who could reach the port and send an accepted Host header could use every tool. Second, the read_query tool accepted any statement that began with WITH, so an INSERT, UPDATE or DELETE behind that prefix ran as a write through the read-only tool. The two defects are independent; the maintainer published them in one advisory and fixed them in one release. The case is in scope because the missing check gates MCP tool execution, and because a tool argument reached database writes outside the read tool's declared scope. Unauthenticated tool calls are routed to Cn-5 and the read tool's failed scope to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms isaacgounton, sqlite-mcp-server and GHSA-r3vr-69wr-qp8c; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published run does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The server supports a bearer token, but authentication was off whenever the token was unset, and the documented Docker command did not set it. [Source](https://github.com/isaacgounton/sqlite-mcp-server/security/advisories/GHSA-r3vr-69wr-qp8c): Impact, first paragraph
- **Reach:** Account or added item. The advisory's severity vector is adjacent network with no privileges: any caller who could reach the published port and send an accepted Host header could use every tool without credentials. [Source](https://github.com/isaacgounton/sqlite-mcp-server/security/advisories/GHSA-r3vr-69wr-qp8c): Impact, first paragraph; Severity, CVSS 3.1 vector AV:A/AC:L/PR:N/UI:N
- **Impact:** Data or action. Such a caller could list, read, write, create and drop tables in the server's database; no host file access was found. [Source](https://github.com/isaacgounton/sqlite-mcp-server/security/advisories/GHSA-r3vr-69wr-qp8c): Impact, first and third paragraphs
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [isaacgounton/sqlite-mcp-server repository security advisory GHSA-r3vr-69wr-qp8c — Unauthenticated network access to the HTTP transport in the documented Docker setup, and read_query accepts WITH-prefixed writes (published 2026-12-06)](https://github.com/isaacgounton/sqlite-mcp-server/security/advisories/GHSA-r3vr-69wr-qp8c)
- [isaacgounton/sqlite-mcp-server README at tag v1.1.0 — Streamable HTTP, Docker and Configuration sections](https://github.com/isaacgounton/sqlite-mcp-server/blob/v1.1.0/README.md?plain=1#L60-L81)
- [isaacgounton/sqlite-mcp-server source at tag v1.1.0 — src/validators.ts, validateReadQuery](https://github.com/isaacgounton/sqlite-mcp-server/blob/v1.1.0/src/validators.ts#L12-L20)
- [isaacgounton/sqlite-mcp-server release v1.1.1 (published 2026-12-06)](https://github.com/isaacgounton/sqlite-mcp-server/releases/tag/v1.1.1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
