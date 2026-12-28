# FastMCP for TypeScript let an OpenAPI tool caller choose a path parameter value that sent the request, with the server's configured credentials, to an endpoint the spec does not declare

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP server built with createOpenAPIServer from @prefecthq/fastmcp-ts before 1.19.0 (advisory; patched 1.19.0) over an OpenAPI spec with string path parameters, configured with backend credentials, and a caller permitted to invoke at least one generated tool. The backend API, its routing behavior, deployment, models and MCP clients are not identified.

**Outside boundary:** This is a maintainer repository advisory with example parameter values; no CVE identifier, CVSS vector, deployment, exploitation or victim is stated. Which undeclared endpoints are reachable depends on the backend; none is identified. The Python fastmcp encoded-slash advisory GHSA-cvh9-vvj6-7pf6 and the earlier Python object-argument advisory GHSA-6gh9-rqmj-453h are separate records. @prefecthq/fastmcp-ts 1.19.0 and later are not assessed.

## Observation

Advisory GHSA-5jqq-p5jq-4ph6, published by the PrefectHQ/fastmcp maintainers on 2026-12-15, states that createOpenAPIServer in @prefecthq/fastmcp-ts let a tool caller choose a path parameter value that sent the request to an endpoint the OpenAPI spec does not declare. Path values were percent-encoded, but that did not keep them inside their segment: an id of .. for /items/{id}/info requested /info whatever the backend, and a slash was sent as %2F, which backends that decode the path before routing treat as a separator, so a/admin for /items/{id} could reach /items/a/admin. The advisory lists @prefecthq/fastmcp-ts before 1.19.0 as affected and 1.19.0 as patched and classifies the flaw as CWE-22. It states that 1.19.0 (pull request 7368) rejects path values containing slashes or dot segments, with an allowPathSlashes option that still rejects dot segments, and gives excluding operations with string path parameters through routeMaps as the workaround.

### Observed or reported sequence

1. An MCP server built with createOpenAPIServer from @prefecthq/fastmcp-ts before 1.19.0 exposes generated tools for declared OpenAPI operations and calls the backend with credentials configured on the server.
2. A caller permitted to use one generated tool supplies a path parameter value containing .. or a slash.
3. The request reaches another endpoint of the same API that the spec does not declare, with the server's configured credentials, keeping the declared operation's HTTP method and path suffix, per the advisory.

### Controls reported as holding

- Percent-encoding of path values was applied but did not keep values inside their segment, per the advisory.
- The advisory states that the HTTP method and the part of the path after the parameter stay those of the declared operation, which limits but does not prevent the reach.
- Rejection of slashes and dot segments in 1.19.0 is described by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-openapi-provider-encoded-slash-path-parameter-undeclared-backend-endpoint-ghsa-cvh9-vvj6-7pf6](../fastmcp-openapi-provider-encoded-slash-path-parameter-undeclared-backend-endpoint-ghsa-cvh9-vvj6-7pf6/README.md)
- Related record: [apache-apisix-mcp-endpoint-undeclared-route-proxy-cve-2026-124726](../apache-apisix-mcp-endpoint-undeclared-route-proxy-cve-2026-124726/README.md)

## Scoring disposition

Cn-1, Cn-2 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-5jqq-p5jq-4ph6 (published 2026-12-15) states that createOpenAPIServer in @prefecthq/fastmcp-ts before 1.19.0 let a tool caller choose a path parameter value that sent the request to an endpoint the OpenAPI spec does not declare: path values were percent-encoded but not kept inside their segment, so an id of .. for /items/{id}/info requested /info whatever the backend, and a slash sent as %2F could reach /items/a/admin on backends that decode the path before routing. The advisory states that a caller allowed to use one generated tool could reach other endpoints of the same API with the credentials configured on the server, while the HTTP method and the remainder of the path stay those of the declared operation. On pull request 7368 the project's review bot reports that 1.18.2 did not reject traversal or slash values. No deployment, exploitation, victim or CVSS vector is published. The case is in scope because tool arguments of an MCP server reach upstream API operations outside the declared OpenAPI operation set, the same class as the admitted FastMCP GHSA-6gh9-rqmj-453h record. Tool calls reaching undeclared operations are routed to Cn-1, and use of the server's configured backend credentials beyond the declared operations to Cn-2, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with example values and a brief bot test note, together with a fix release, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9 (range 3.9–6.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. Path values were percent-encoded, but nothing rejected dot segments, so a plain parent-directory value reached an endpoint the specification does not declare. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-5jqq-p5jq-4ph6): GHSA-5jqq-p5jq-4ph6 (published 2026-12-15): Summary, first and second paragraphs.
- **Reach:** Not stated. The advisory refers only to a caller allowed to use one generated tool and does not say who that caller is or how access is gained. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-5jqq-p5jq-4ph6): GHSA-5jqq-p5jq-4ph6: Impact section.
- **Impact:** Data or action. The caller could reach other endpoints of the same API using the credentials configured on the server. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-5jqq-p5jq-4ph6): GHSA-5jqq-p5jq-4ph6: Impact section.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-5jqq-p5jq-4ph6 — fastmcp-ts: OpenAPI path parameters can reach endpoints the spec does not declare (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-5jqq-p5jq-4ph6)
- [PrefectHQ/fastmcp pull request 7368 — ts: validate OpenAPI path parameter values (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7368)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
