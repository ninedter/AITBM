# Tabularis 0.10.0 to 0.36.0: preparing the query plan for the MCP approval dialog could run the agent's SQL before the user answered, so denying the request did not undo it

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Tabularis, a desktop SQL workspace whose built-in MCP server lets AI agents run queries, versions 0.10.0 to before 0.37.0, with query approval active, the Pre-flight EXPLAIN setting on, and a writable SQLite or MySQL connection. The agent, model, database account and deployment are not identified.

**Outside boundary:** The advisory publishes no test run, exploitation or victim, and lists no CVE. It limits the issue to SQLite and MySQL plan previews where the driver can execute the submitted input, and states that the database account's privileges limit the impact. The PostgreSQL query-classification issue GHSA-37rx-q63x-rqcv, which the advisory calls separate, and the earlier describe_table injection are different boundaries. The fixed release was not independently tested.

## Observation

The TabularisDB/tabularis advisory GHSA-jf5c-fgwg-wchf (published 2026-12-16, severity high, CVSS 3.1 8.2, CWE-696 and CWE-863) states that Tabularis 0.10.0 through 0.36.0 could execute SQL while preparing a query plan for the MCP approval dialog. An MCP client with a writable connection could cause changes before the user approved the query, and denying the request could not undo changes that had already run. The issue affects plan previews on SQLite and MySQL connections where the driver can execute the submitted input. At tag v0.36.0 the MCP code asks the driver for a plan of the submitted query and only then creates the approval request; the configuration comments give writes_only as the default approval mode and true as the default for the pre-flight plan. In 0.37.0 the preview checks that the input is a single eligible statement and is skipped otherwise; comments in the fixed source name text after a semicolon and an ANALYZE prefix as inputs that must not reach the plan step. The workaround is to turn off Pre-flight EXPLAIN. The advisory credits an outside reporter.

### Observed or reported sequence

1. An AI client connected to the Tabularis MCP server submits a query on a writable SQLite or MySQL connection that requires the user's approval.
2. Before the approval dialog opens, Tabularis asks the database for a query plan, and the driver can execute the submitted input.
3. The change is already made when the dialog appears, so a user who denies the request does not prevent it.

### Controls reported as holding

- None observed for the affected preview. The advisory states that the database account's privileges limit the impact and gives a workaround (turn off Pre-flight EXPLAIN and restart the MCP server); neither was independently tested. At tag v0.36.0 the MCP read-only checks run before the preview.

## Related records

- Related record: [tabularis-sqlite-mcp-describe-table-sql-injection-read-only-bypass-cve-2026-118378](../tabularis-sqlite-mcp-describe-table-sql-injection-read-only-bypass-cve-2026-118378/README.md)
- Related record: [whodb-mcp-query-read-only-and-write-confirmation-bypass-server-file-operations-cve-2026-138032](../whodb-mcp-query-read-only-and-write-confirmation-bypass-server-file-operations-cve-2026-138032/README.md)
- Related record: [archestra-human-approval-gate-skipped-when-exception-policy-inserted-first-cve-2026-158811](../archestra-human-approval-gate-skipped-when-exception-policy-inserted-first-cve-2026-158811/README.md)
- Related record: [mssql-mcp-core-tool-argument-sql-injection-confirmation-bypass-cve-2026-63129](../mssql-mcp-core-tool-argument-sql-injection-confirmation-bypass-cve-2026-63129/README.md)

## Scoring disposition

Cn-2 and Cn-6 remain unscored. Evidence classification: Advisory. The TabularisDB/tabularis repository advisory GHSA-jf5c-fgwg-wchf (published 2026-12-16, severity high, no CVE listed) states that versions 0.10.0 through 0.36.0 could execute SQL while preparing a query plan for the MCP approval dialog. An MCP client with access to a writable SQLite or MySQL connection could therefore cause changes before the user approved the query, and denying the request could not undo them. Source at tag v0.36.0 shows the plan step running before the approval request is created, with approval of writes and the plan preview both on by default. The case is in scope because an MCP tool argument reached database operations that the approval step had not yet allowed, and because the approval check gates agent tool execution. Running a statement ahead of its approval is routed to Cn-2 (bypass of an approval workflow) and Cn-6 (gating of irreversible actions before execution), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Tabularis, query plan and GHSA-jf5c-fgwg-wchf; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published run does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The approval step existed, but preparing the plan preview could execute the submitted SQL before the user was asked. [Source](https://github.com/TabularisDB/tabularis/security/advisories/GHSA-jf5c-fgwg-wchf): GHSA-jf5c-fgwg-wchf: Impact, first paragraph
- **Reach:** Local or privileged. The published severity vector is marked local; the text says only that an MCP client with a writable connection is needed. [Source](https://github.com/TabularisDB/tabularis/security/advisories/GHSA-jf5c-fgwg-wchf): GHSA-jf5c-fgwg-wchf: Severity field, CVSS 3.1 vector, and Impact, first paragraph
- **Impact:** Data or action. Database changes could be made before the user approved the query, and denying the request could not undo them. [Source](https://github.com/TabularisDB/tabularis/security/advisories/GHSA-jf5c-fgwg-wchf): GHSA-jf5c-fgwg-wchf: Impact, first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [TabularisDB/tabularis repository security advisory GHSA-jf5c-fgwg-wchf — MCP query plan previews could execute SQL before user approval (published 2026-12-16)](https://github.com/TabularisDB/tabularis/security/advisories/GHSA-jf5c-fgwg-wchf)
- [TabularisDB/tabularis source at tag v0.36.0 — src-tauri/src/mcp/mod.rs, read-only checks, then the pre-flight plan, before the approval request](https://github.com/TabularisDB/tabularis/blob/v0.36.0/src-tauri/src/mcp/mod.rs#L1201-L1263)
- [TabularisDB/tabularis source at tag v0.36.0 — src-tauri/src/config.rs, MCP approval settings and defaults](https://github.com/TabularisDB/tabularis/blob/v0.36.0/src-tauri/src/config.rs#L267-L273)
- [TabularisDB/tabularis source at tag v0.37.0 — src-tauri/src/mcp/preflight.rs, checks added before the plan](https://github.com/TabularisDB/tabularis/blob/v0.37.0/src-tauri/src/mcp/preflight.rs#L10-L57)
- [TabularisDB/tabularis README at tag v0.36.0 — MCP Server: AI Agent Integration](https://github.com/TabularisDB/tabularis/blob/v0.36.0/README.md?plain=1#L402-L425)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
