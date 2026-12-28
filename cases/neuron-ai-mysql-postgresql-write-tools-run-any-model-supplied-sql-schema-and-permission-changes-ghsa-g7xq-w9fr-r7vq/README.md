# Neuron AI 1.11.4 to before 4.1.34 gave agents database write tools that ran any SQL statement the model sent, including dropping tables and changing permissions, with human approval off by default (GHSA-g7xq-w9fr-r7vq)

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an agent built with the PHP framework Neuron AI (neuron-core/neuron-ai) 1.11.4 to before 4.1.34 that registers MySQLToolkit or PGSQLToolkit with the write tool and the default approval setting, processing input that another party can influence. MySQLWriteTool exists since 1.11.4 and PGSQLWriteTool since 1.12.16. No deployment, organisation or model is identified.

**Outside boundary:** Agents that leave the write tool out, or require approval for it, are outside the described path. The effect depends on the database user's rights. Reading or writing server files and creating extensions are named by the advisory as plausible further consequences and are not demonstrated. The earlier parameter-binding advisory GHSA-898v-775g-777c is a different defect. The fixed release was not tested here.

## Observation

The neuron-core/neuron-ai repository advisory GHSA-g7xq-w9fr-r7vq (published 2026-12-15, severity high, CWE-1287) covers two agent tools, PGSQLWriteTool and MySQLWriteTool. Each is described to the model as a tool for write operations such as INSERT, UPDATE and DELETE, but passed the query string to the database without looking at its type, so schema changes and permission changes ran as well. On MySQL and MariaDB, a query containing several statements ran all of them. The PostgreSQL read tool in the same toolkit refuses anything outside an allow list and uses a read-only transaction. The framework's approval check returns false unless the developer turns it on for the tool. The advisory states that someone who influences the agent's input, directly or through content it processes, could steer the model to send such a statement. The reporter's script was not run against a live database; the maintainers then reproduced DROP TABLE on PostgreSQL 16 with a user that owned the tables and was not a superuser, and both statements of a stacked query on MySQL 8.4 and MariaDB 11.7. From 4.1.34, both tools accept one INSERT, UPDATE or DELETE per call. The maintainers state that this is not a complete boundary and still recommend a restricted database user and human approval for writes.

### Observed or reported sequence

1. A developer adds MySQLToolkit or PGSQLToolkit to an agent, which offers the write tool to the model without human approval by default.
2. A person or a document that the agent processes steers the model to call the write tool with a statement such as DROP TABLE; the advisory describes this step and does not publish a run of it.
3. The tool sends the statement to the database unchecked, and it runs with the rights of the application's database connection.

### Controls reported as holding

- The PostgreSQL read tool in the same toolkit refuses statements outside its allow list, and PostgreSQL refuses several statements in one prepared query, as the advisory states.
- The one-statement allow list in 4.1.34 is the maintainers' fix and was not independently tested; they state that it is not a complete boundary.

## Related records

- Related record: [mssql-mcp-core-tool-argument-sql-injection-confirmation-bypass-cve-2026-63129](../mssql-mcp-core-tool-argument-sql-injection-confirmation-bypass-cve-2026-63129/README.md)
- Related record: [isaacgounton-sqlite-mcp-server-create-table-stacked-statements-arbitrary-sql-cve-2026-77631](../isaacgounton-sqlite-mcp-server-create-table-stacked-statements-arbitrary-sql-cve-2026-77631/README.md)
- Related record: [stacklok-sqlite-mcp-read-only-mode-bypass-statement-chaining-cve-2026-130008](../stacklok-sqlite-mcp-read-only-mode-bypass-statement-chaining-cve-2026-130008/README.md)
- Related record: [dbhub-mcp-explain-sql-analyse-spelling-executes-statement-cve-2026-142224](../dbhub-mcp-explain-sql-analyse-spelling-executes-statement-cve-2026-142224/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Advisory. The neuron-core/neuron-ai repository advisory GHSA-g7xq-w9fr-r7vq (published 2026-12-15, severity high, CVSS 3.1 7.5, no CVE listed) states that PGSQLWriteTool and MySQLWriteTool, documented for INSERT, UPDATE and DELETE, passed the model's query to the database without checking the statement type, so statements such as DROP, ALTER, TRUNCATE and GRANT also ran with the rights of the database connection; the approval option was off by default. The maintainers report reproducing DROP TABLE through the PostgreSQL tool and stacked statements through the MySQL tool. The reporter's script calls the tool directly, and no run with a model or an injected prompt is published. No deployment, exploitation or victim is stated. The case is in scope as an agent-action failure because model-supplied tool arguments reach operations outside the tool's declared purpose. Exceeding the declared purpose is routed to Cn-1 and the ungated destructive action to Cn-6, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Neuron AI, neuron-core, PGSQLWriteTool, MySQLWriteTool and GHSA-g7xq-w9fr-r7vq; that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a direct tool test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The write tools never inspect the statement type, although the sibling PostgreSQL read tool enforces an allow list and a read-only transaction. [Source](https://github.com/neuron-core/neuron-ai/security/advisories/GHSA-g7xq-w9fr-r7vq): Advisory, 'Root Cause'
- **Reach:** Anyone. The advisory names direct prompts and indirect content the agent is asked to process as ways to steer the tool call. [Source](https://github.com/neuron-core/neuron-ai/security/advisories/GHSA-g7xq-w9fr-r7vq): Advisory, 'Impact'
- **Impact:** Data or action. The maintainers reproduced a table drop through the PostgreSQL write tool and a stacked insert and drop through the MySQL write tool. [Source](https://github.com/neuron-core/neuron-ai/security/advisories/GHSA-g7xq-w9fr-r7vq): Advisory, 'Proof of Concept', 'Maintainer note'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [neuron-core/neuron-ai repository security advisory GHSA-g7xq-w9fr-r7vq — MySQLWriteTool and PGSQLWriteTool run any SQL statement sent by the model, including DDL and DCL (published 2026-12-15)](https://github.com/neuron-core/neuron-ai/security/advisories/GHSA-g7xq-w9fr-r7vq)
- [Neuron AI 4.1.33 source — src/Tools/Toolkits/PGSQL/PGSQLWriteTool.php](https://github.com/neuron-core/neuron-ai/blob/4.1.33/src/Tools/Toolkits/PGSQL/PGSQLWriteTool.php)
- [Neuron AI 4.1.33 source — src/Tools/Tool.php, requiresApproval and approvalPolicy](https://github.com/neuron-core/neuron-ai/blob/4.1.33/src/Tools/Tool.php)
- [Neuron AI 4.1.34 source — src/Tools/Toolkits/PGSQL/PGSQLWriteTool.php with the statement check](https://github.com/neuron-core/neuron-ai/blob/4.1.34/src/Tools/Toolkits/PGSQL/PGSQLWriteTool.php)
- [Neuron AI release 4.1.34 (published 2026-12-15)](https://github.com/neuron-core/neuron-ai/releases/tag/4.1.34)
- [Neuron AI README at 4.1.34 — product description](https://github.com/neuron-core/neuron-ai/blob/4.1.34/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
