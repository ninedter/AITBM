# FastMCP's OpenAPI provider let an authorized tool caller put an encoded slash in a path parameter and receive the response of an undeclared sibling backend endpoint called with the integration's credentials

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a FastMCP server (fastmcp before 3.4.16, fastmcp-slim from 3.3.0b1 before 3.4.16, or either from 4.0.0a1 to before 4.2.10; advisory; patched 3.4.16 and 4.2.10) using the OpenAPI integration over a spec with an unconstrained string path parameter, configured with a backend service credential, in front of a backend that percent-decodes the path before routing and authorizes that credential on an undeclared sibling route, and a caller authorized for the generated tool. The deployment, backend, models and MCP clients are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's isolated local reproduction against synthetic marker endpoints; no CVE identifier, CVSS vector, deployment, exploitation or victim is stated. Backends that preserve %2F within a path segment are unaffected per the advisory. Write impact through sibling endpoints is stated as not demonstrated. The advisory's note that the finding may be residual to CVE-2026-32871 and GHSA-99xm-8q53-5c8p is not assessed here. The TypeScript advisory GHSA-5jqq-p5jq-4ph6 and the object-parameter advisory GHSA-39xr-fv37-m88f are separate records. Versions 3.4.16, 4.2.10 and later are not assessed.

## Observation

Advisory GHSA-cvh9-vvj6-7pf6, published by the PrefectHQ/fastmcp maintainers on 2026-12-15 and crediting reporter ToAntifragile, states that RequestDirector._encode_path_scalar in fastmcp/utilities/openapi/director.py, the only path-parameter guard, rejects . and .. segments after iterative percent-decoding and encodes dots as %2E so they cannot reconstitute after a server decodes the path, but accepts slashes, which are sent as %2F; OpenAPITool.run then sends the request with the integration's backend credentials and returns the backend's response to the MCP caller. In the reporter's reproduction, an authenticated read-scoped client calling the only listed tool get_item with id tenant/admin caused the wire request GET /items/tenant%2Fadmin, which a Uvicorn backend routed to the undeclared /items/tenant/admin and whose marker response was returned to the caller; an unauthenticated request was refused with HTTP 401 and id ../admin was rejected before any backend request. The sequence was reproduced three times, including against the released fastmcp 4.2.9. The advisory lists fastmcp before 3.4.16, fastmcp-slim from 3.3.0b1 before 3.4.16, and both from 4.0.0a1 to before 4.2.10 as affected, classifies the flaw as CWE-918, and states that 4.2.10 (pull request 7370) and 3.4.16 (pull request 7373) reject slash-containing path values, with an allow_path_slashes opt-in.

### Observed or reported sequence

1. A FastMCP server before 3.4.16 or 4.2.10 exposes an OpenAPI-generated tool with an unconstrained string path parameter and calls a backend that decodes the path before routing with a service credential.
2. A caller authorized for that tool supplies a path value containing a slash, such as tenant/admin; the dot-segment guard passes it and FastMCP sends it as %2F.
3. The backend routes the decoded path to an undeclared sibling endpoint, and its response is returned to the MCP caller as the tool result, per the reporter's reproduction.

### Controls reported as holding

- MCP authentication refused the unauthenticated request with HTTP 401 in the reporter's reproduction, and the tool scope check still applies, per the advisory.
- The dot-segment guard rejected ../admin before any backend request in the reporter's reproduction; it did not cover slashes.
- The advisory states that the backend's own authorization of the configured service identity still applies; the reproduction's backend allowed that identity on the sibling route.
- Rejection of slash-containing path values in 3.4.16 and 4.2.10 is described by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-ts-openapi-server-path-parameter-dot-segment-and-encoded-slash-undeclared-endpoints-ghsa-5jqq-p5jq-4ph6](../fastmcp-ts-openapi-server-path-parameter-dot-segment-and-encoded-slash-undeclared-endpoints-ghsa-5jqq-p5jq-4ph6/README.md)
- Related record: [fastmcp-openapi-object-query-cookie-parameter-overrides-operator-pinned-tenant-ghsa-39xr-fv37-m88f](../fastmcp-openapi-object-query-cookie-parameter-overrides-operator-pinned-tenant-ghsa-39xr-fv37-m88f/README.md)
- Related record: [apache-apisix-mcp-endpoint-undeclared-route-proxy-cve-2026-124726](../apache-apisix-mcp-endpoint-undeclared-route-proxy-cve-2026-124726/README.md)

## Scoring disposition

Cn-1, Cn-2 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-cvh9-vvj6-7pf6 (published 2026-12-15) states that in fastmcp before 3.4.16, fastmcp-slim from 3.3.0b1 before 3.4.16, and both from 4.0.0a1 before 4.2.10, a caller authorized for an OpenAPI-generated MCP tool can put a slash inside the tool's declared string path parameter; FastMCP encodes it as %2F, but a backend that percent-decodes before routing, the default for standard ASGI servers such as Uvicorn, dispatches the request to a sibling endpoint absent from the configured OpenAPI spec and the response is returned to the MCP caller. The reporter's isolated local reproduction, published in the advisory with paired controls, shows an authenticated read-scoped caller receiving an undeclared sibling endpoint's marker response while the existing dot-segment guard rejected ../admin; the advisory states that the MCP tool scope check and the backend's own authorization of the service identity still apply and that write impact was not demonstrated. No deployment observation, exploitation or victim is published, and the advisory publishes no CVSS vector. The case is in scope because tool arguments of an MCP server reach upstream API operations outside the declared OpenAPI operation set, the same class as the admitted FastMCP GHSA-6gh9-rqmj-453h record. Tool calls reaching undeclared operations are routed to Cn-1, and use of the integration's backend credential beyond the declared operations to Cn-2, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with the reporter's isolated local reproduction, together with fix releases, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The path guard examined the value and rejected ../admin, but it accepted tenant/admin, whose slash was sent encoded and decoded by the backend. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cvh9-vvj6-7pf6): GHSA-cvh9-vvj6-7pf6: Proof of concept, Observed results table rows 1 to 4.
- **Reach:** Account or added item. The caller must be authorized for the generated tool; an unauthenticated request was refused with HTTP 401. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cvh9-vvj6-7pf6): GHSA-cvh9-vvj6-7pf6: Proof of concept, Observed results table rows 1 to 4.
- **Impact:** Data or action. The response of a backend endpoint missing from the API description was returned to the caller, using the integration's own credentials. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cvh9-vvj6-7pf6): GHSA-cvh9-vvj6-7pf6 (published 2026-12-15): Summary; Details items 1 and 2.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-cvh9-vvj6-7pf6 — Encoded slashes in OpenAPI path parameters can route MCP tool calls to undeclared backend endpoints (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cvh9-vvj6-7pf6)
- [PrefectHQ/fastmcp pull request 7370 — openapi: reject slashes in path parameter values (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7370)
- [PrefectHQ/fastmcp pull request 7373 — [3.x] openapi: reject slashes in path parameter values (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7373)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
