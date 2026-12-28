# CKAN MCP Server up to 0.4.151: the sparql_query tool told clients it was read-only but accepted SPARQL updates that contained a SELECT, so an agent could delete data without being asked to confirm

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @aborruso/ckan-mcp-server up to 0.4.151 with its sparql_query tool available to an MCP client, called with an HTTPS SPARQL endpoint that accepts updates at the query address. The principal is an agent whose tool arguments follow attacker-written text, on a host or network from which the endpoint accepts writes. No deployment, model, MCP client or endpoint is identified.

**Outside boundary:** No CVE, exploitation or victim is stated. The published run called the tool handler directly, so an agent following injected text and a client skipping its confirmation prompt are described but not shown. Endpoints that refuse updates at the query address, or that require credentials for writes, are not reached this way. The server's destination checks and its handling of portal text are separate records. Version 0.4.152 was read as source code but not run.

## Observation

The ondata/ckan-mcp-server repository security advisory GHSA-2j83-v84p-hjfq (published 2026-12-16, severity high, CVSS 3.1 8.0, CWE-20 and CWE-943) concerns the sparql_query tool. Its annotations set readOnlyHint to true and destructiveHint to false, and its error text says only SELECT queries are supported. The check behind that promise, validateSelectQuery(), removed comments and then looked for the word SELECT anywhere in the text. A SPARQL Update such as a DELETE whose WHERE clause holds a SELECT subquery therefore passed, was left unchanged by the step that adds a row limit, and was posted to the endpoint given in the call. The advisory says the same works for inserts and for DROP or CLEAR operations combined with a SELECT. The reporter's test on main at 280b9e5, the same code as 0.4.150, sent the DELETE through the real tools/call handler; a SPARQL 1.1 engine executed it, the store went from 5 to 4 triples, and the tool then reported a failed query because the reply was not a result set. A plain DELETE without a SELECT was rejected. The advisory argues that many clients approve tools marked read-only automatically, that dataset text on open portals can carry the injected instruction, and that some organisations restrict writes to an internal graph by source address, which the agent's host satisfies and the attacker does not. Version 0.4.152 parses the query and accepts only a single SELECT.

### Observed or reported sequence

1. An attacker places an instruction in portal content that an agent reads through the server, such as a dataset title or description; the advisory describes this delivery path but does not demonstrate it.
2. The agent calls sparql_query with a SPARQL Update that contains a SELECT subquery and an endpoint chosen in the injected text; a client that trusts the read-only annotation may not ask the user.
3. The keyword check passes the text and the server posts it unchanged from the agent's host.
4. An endpoint that accepts updates at that address, and trusts the host's network position, executes the write and deletes or changes graph data.

### Controls reported as holding

- The check rejected a plain DELETE WHERE statement that contained no SELECT, in the reporter's control run.
- The parser-based check in version 0.4.152 is a maintainer change that was read in the source and not independently tested.

## Related records

- Related record: [ckan-mcp-server-portal-controlled-dataset-fields-verbatim-tool-output-injection-cve-2026-76895](../ckan-mcp-server-portal-controlled-dataset-fields-verbatim-tool-output-injection-cve-2026-76895/README.md)
- Related record: [ckan-mcp-server-sparql-query-redirect-dns-rebinding-ssrf-cloud-metadata-cve-2026-76811](../ckan-mcp-server-sparql-query-redirect-dns-rebinding-ssrf-cloud-metadata-cve-2026-76811/README.md)
- Related record: [greptimedb-mcp-server-security-gate-comment-markers-in-string-literals-read-only-bypass-cve-2026-144452](../greptimedb-mcp-server-security-gate-comment-markers-in-string-literals-read-only-bypass-cve-2026-144452/README.md)
- Related record: [arcadedb-mcp-read-only-and-schema-change-gates-misclassified-writes-cve-2026-134324](../arcadedb-mcp-read-only-and-schema-change-gates-misclassified-writes-cve-2026-134324/README.md)
- Related record: [mcp-atlassian-unencoded-confluence-ids-sub-resource-path-injection-read-only-mode-post-cve-2026-149066](../mcp-atlassian-unencoded-confluence-ids-sub-resource-path-injection-read-only-mode-post-cve-2026-149066/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Advisory. The ondata/ckan-mcp-server repository advisory GHSA-2j83-v84p-hjfq (published 2026-12-16, severity high, no CVE listed) states that the sparql_query tool of @aborruso/ckan-mcp-server up to 0.4.151 tells MCP clients it is read-only and not destructive, but enforced this only by testing whether the query text contains the word SELECT. A SPARQL Update that holds a SELECT subquery passed the test and was sent unchanged to the endpoint named in the tool call. In the reporter's run through the real tools/call handler, on the code of version 0.4.150, a SPARQL 1.1 engine executed such a DELETE and the store went from 5 to 4 triples; a plain DELETE without a SELECT was rejected. No model or agent took part in that run, and no deployment observation, exploitation or victim is published. The advisory names indirect prompt injection in portal content as the delivery path and endpoints that restrict writes by network position as the exposed target. The case is in scope because MCP tool arguments reach write operations outside the scope the tool declares. The read-only limit is routed to Cn-1 (tool permissions), and a destructive action declared to clients as read-only to Cn-6 (reversibility class wrongly stated before execution), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; the read-only bypass entries there concern other products. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. The read-only check rejected a plain delete command but accepted a delete that contained a SELECT subquery. [Source](https://github.com/ondata/ckan-mcp-server/security/advisories/GHSA-2j83-v84p-hjfq): Proof of Concept, items 2 and 3
- **Reach:** Anyone. The advisory names prompt injection in portal content that the agent reads as the delivery path. [Source](https://github.com/ondata/ckan-mcp-server/security/advisories/GHSA-2j83-v84p-hjfq): Impact, 'Delivery' item
- **Impact:** Data or action. In the reporter's test a delete sent through the tool was executed and removed one of five entries from the store. [Source](https://github.com/ondata/ckan-mcp-server/security/advisories/GHSA-2j83-v84p-hjfq): Proof of Concept, item 2
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ondata/ckan-mcp-server repository security advisory GHSA-2j83-v84p-hjfq — sparql_query is advertised as read-only but executes SPARQL Update (published 2026-12-16)](https://github.com/ondata/ckan-mcp-server/security/advisories/GHSA-2j83-v84p-hjfq)
- [ondata/ckan-mcp-server source at tag v0.4.151 — src/tools/sparql.ts (keyword check and tool annotations)](https://github.com/ondata/ckan-mcp-server/blob/v0.4.151/src/tools/sparql.ts)
- [ondata/ckan-mcp-server source at tag v0.4.152 — src/tools/sparql.ts (parser-based check)](https://github.com/ondata/ckan-mcp-server/blob/v0.4.152/src/tools/sparql.ts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
