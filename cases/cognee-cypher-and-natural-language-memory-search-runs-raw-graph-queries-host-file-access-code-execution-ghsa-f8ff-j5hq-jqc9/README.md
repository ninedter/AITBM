# Cognee before 1.6.5: two memory search types, on by default, passed raw graph queries to an engine inside the API server, so a user with read access to one dataset could read and write host files and run native code (GHSA-f8ff-j5hq-jqc9)

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Cognee API server, a self-hosted memory platform for AI agents, version 1.6.4 or earlier in its default configuration (GRAPH_DATABASE_PROVIDER=ladybug, ALLOW_CYPHER_QUERY unset), and a signed-in user who can read at least one dataset, including one they created. No deployment, organisation, agent or model is identified.

**Outside boundary:** Deployments that set ALLOW_CYPHER_QUERY=false were not affected, according to the advisory. With another graph backend the file and extension clauses fall away but raw graph queries remain possible; that configuration is not assessed here. No exploitation or victim is reported. The advisory does not demonstrate a prompt or a stored document that makes the model write a harmful query. From 1.6.5 an operator can still switch raw queries on, with the engine's full capabilities. Whether Cognee's hosted service was exposed is not stated.

## Observation

Cognee describes itself as an open-source memory platform that gives AI agents long-term memory across sessions. Its advisory of December 5, 2026 states that before version 1.6.5 two search types, CYPHER and NATURAL_LANGUAGE, were enabled by default. The search endpoint POST /api/v1/search, and the SDK's search() and recall() with an explicit type, handed the caller's graph query unchanged to the engine. The default engine, Ladybug (Kuzu), runs inside the API server process, and its query language can read files, write files and load native extensions. An ordinary user with read access to one dataset could therefore read and write files on the server host and load native code into the API process. The only guard was a setting, ALLOW_CYPHER_QUERY, which defaulted to on; no role or write permission was checked, and the separation of datasets did not help because these clauses act on the host and not on graph data. The advisory says native code execution was shown in a reporter's proof of concept against 1.6.3. The two reporters it credits are Nelson Spence (Project Navi) and Sanaan Fayaz Wani. In the published 1.6.4 source, the natural-language type asks a language model to write the graph query and runs the result without checking it, and the project's MCP server lists both types as values an MCP client can choose for its recall tool. The fix, pull request 5844, opened on October 14 and merged on October 15, 2026, makes both types opt-in from version 1.6.5. Version 1.6.6 also keeps automatic routing from selecting a Cypher type. The maintainers score the flaw 8.8 under CVSS 3.1; no CVE is listed.

### Observed or reported sequence

1. A person with an ordinary account and read access to one dataset calls the search endpoint and selects the CYPHER search type.
2. The query contains engine clauses that act on the host, such as reading a file, writing a file or loading an extension library.
3. The server checks only that the user may read the dataset and passes the query unchanged to the graph engine inside its own process.
4. The engine reads or writes the host file, or loads the supplied library, so code runs with the API server's authority.

### Controls reported as holding

- Deployments that had set ALLOW_CYPHER_QUERY=false were not affected, according to the advisory; this was not the default.
- None observed in the default configuration. The read-permission check on the dataset and the per-dataset graph isolation did not limit clauses that act on the host. The opt-in default in 1.6.5 came with the fix and was not independently tested.

## Related records

- Related record: [laminar-shared-evaluation-link-request-supplied-sql-reads-unshared-agent-traces-cve-2026-156142](../laminar-shared-evaluation-link-request-supplied-sql-reads-unshared-agent-traces-cve-2026-156142/README.md)
- Related record: [everos-agent-memory-knowledge-document-upload-filename-path-traversal-cve-2026-115875](../everos-agent-memory-knowledge-document-upload-filename-path-traversal-cve-2026-115875/README.md)
- Related record: [mcp-memory-service-streamable-http-exposes-local-only-ingest-tools-host-file-read-cve-2026-157284](../mcp-memory-service-streamable-http-exposes-local-only-ingest-tools-host-file-read-cve-2026-157284/README.md)
- Related record: [mem0-graphiti-native-deletion-leaves-agent-memory-facts-in-graph-storage-arxiv-2612-21492](../mem0-graphiti-native-deletion-leaves-agent-memory-facts-in-graph-storage-arxiv-2612-21492/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The Cognee maintainers' advisory GHSA-f8ff-j5hq-jqc9 (published 2026-12-05, severity high, CWE-73, CWE-94 and CWE-862, no CVE listed) states that before 1.6.5 the CYPHER and NATURAL_LANGUAGE search types were on by default and passed graph queries unchanged to Ladybug, the default graph engine, which runs inside the API server and can read and write host files and load native extensions. A signed-in user with read access to any one dataset could therefore read and write files on the server and run native code in the API process; the advisory says native code execution was demonstrated in a reporter's proof of concept against 1.6.3, which is not published with the advisory. The case is in scope because the endpoint reads an agent's long-term memory store and lacked an authorization check for raw graph queries; for the NATURAL_LANGUAGE type a language model writes the query that the server then runs. The demonstrated route is a caller who supplies the query; a model-written query that reaches host files is not demonstrated. A memory search that reaches the host's files and code is routed to Cn-1, and read access to one dataset turning into code execution with the server's authority to Cn-2, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Cognee, Cypher, knowledge graph and GHSA-f8ff-j5hq-jqc9. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that refers to an unpublished proof of concept does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. A setting could turn raw graph queries off but shipped switched on, and no role or write permission was checked before the query reached the engine. [Source](https://github.com/topoteretes/cognee/security/advisories/GHSA-f8ff-j5hq-jqc9): Summary, second paragraph
- **Reach:** Account or added item. An ordinary signed-in account that can read one dataset, including one it created itself, is enough to send the query. [Source](https://github.com/topoteretes/cognee/security/advisories/GHSA-f8ff-j5hq-jqc9): Impact, paragraph after the CVSS vector
- **Impact:** Full control. A reporter's proof of concept against version 1.6.3 loaded an attacker-supplied library and ran native code inside the API server process. [Source](https://github.com/topoteretes/cognee/security/advisories/GHSA-f8ff-j5hq-jqc9): Impact, third bullet
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [topoteretes/cognee repository security advisory GHSA-f8ff-j5hq-jqc9 — Authenticated remote code execution via CYPHER / NATURAL_LANGUAGE search on the embedded Ladybug graph engine (published 2026-12-05)](https://github.com/topoteretes/cognee/security/advisories/GHSA-f8ff-j5hq-jqc9)
- [topoteretes/cognee pull request 5844 — Disable Cypher search types by default (opened 2026-10-14, merged 2026-10-15)](https://github.com/topoteretes/cognee/pull/5844)
- [topoteretes/cognee source at tag v1.6.4 — natural-language retriever: model-written graph query and its execution](https://github.com/topoteretes/cognee/blob/v1.6.4/cognee/modules/retrieval/natural_language_retriever.py#L111-L157)
- [topoteretes/cognee source at tag v1.6.4 — MCP server recall tool and its search_type values](https://github.com/topoteretes/cognee/blob/v1.6.4/cognee-mcp/src/server.py#L530-L611)
- [topoteretes/cognee README at tag v1.6.4 — product description](https://github.com/topoteretes/cognee/blob/v1.6.4/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
