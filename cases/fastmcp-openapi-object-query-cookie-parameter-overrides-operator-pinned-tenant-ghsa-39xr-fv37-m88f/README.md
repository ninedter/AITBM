# FastMCP's OpenAPI integration expanded caller-chosen object keys into query parameters and cookies, so an MCP client or a model acting on untrusted content could replace a tenant value the operator pinned on the HTTP client

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a FastMCP server (fastmcp or fastmcp-slim 4.0.0a1 to before 4.2.10; advisory; patched 4.2.10) using the OpenAPI integration for an operation that declares an object-typed query or cookie parameter in an affected serialization style, with the operator scoping upstream requests through params or cookies on the HTTP client or a hidden pinned tool parameter, and a caller allowed to call the tool. The deployment, backend, models and MCP clients are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's local proof of concept against test backends on 127.0.0.1; no CVE identifier, deployment, exploitation or victim is stated. The advisory's tested-versions table also lists 3.4.x releases as affected for query values, but the advisory's affected-products field lists only 4.0.0a1 to before 4.2.10, and this record follows that field. Header and path parameters and explode-false or deepObject object parameters are stated as not affected. The hidden-parameter variant's outcome depends on which repeated value the backend reads. The encoded-slash advisory GHSA-cvh9-vvj6-7pf6 and the earlier GHSA-6gh9-rqmj-453h are separate records. Version 4.2.10 and later are not assessed.

## Observation

Advisory GHSA-39xr-fv37-m88f, published by the PrefectHQ/fastmcp maintainers on 2026-12-15 and crediting reporter ar-ramchandra, states that for an exploded object query parameter _serialize_query_params emits each key as its own parameter and httpx merges request params over the client's params by name, so a matching key replaces the operator's value, while a key matching a declared hidden parameter produces a repeated name; _serialize_cookie_params does the same for cookies from 4.2.5. It states that on 4.2.9 additionalProperties false with strict_input_validation did not stop the expansion, and that undeclared keys such as include_deleted reached the backend. In the reporter's proof of concept, with the tenant pinned on the HTTP client the upstream request became /items?tenant=globex&status=open and returned globex's records; with the tenant hidden and pinned through a ToolTransform both values were sent, the caller's first, and a backend reading the first value returned globex's records. The advisory lists fastmcp and fastmcp-slim 4.0.0a1 to before 4.2.10 as affected, classifies the flaw as CWE-235 and CWE-639, publishes CVSS 3.1 5.9 and states that 4.2.10 (pull request 7371) refuses object keys the schema forbids and undeclared keys that match another parameter of the request or a cookie configured on the HTTP client.

### Observed or reported sequence

1. A FastMCP server before 4.2.10 exposes an OpenAPI-generated tool whose operation declares an object-typed query or cookie parameter, and the operator pins a tenant or other scoping value on the HTTP client or in a hidden tool parameter.
2. A caller allowed to call the tool, or a model acting on untrusted content per the advisory's threat model, adds a key matching the pinned parameter name inside the object argument.
3. The expanded key replaces the operator's client-configured value or is sent ahead of the hidden pinned value, and the backend returns another tenant's records, per the reporter's proof of concept.

### Controls reported as holding

- Header parameters kept an X-Api-Key configured on the client, and path parameters were not affected, per the advisory's table.
- Strict input validation with additionalProperties false did not stop the expansion on 4.2.9, per the advisory.
- Refusal of forbidden and undeclared matching keys in 4.2.10 is described by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-openapi-provider-encoded-slash-path-parameter-undeclared-backend-endpoint-ghsa-cvh9-vvj6-7pf6](../fastmcp-openapi-provider-encoded-slash-path-parameter-undeclared-backend-endpoint-ghsa-cvh9-vvj6-7pf6/README.md)
- Related record: [fastmcp-ts-openapi-server-path-parameter-dot-segment-and-encoded-slash-undeclared-endpoints-ghsa-5jqq-p5jq-4ph6](../fastmcp-ts-openapi-server-path-parameter-dot-segment-and-encoded-slash-undeclared-endpoints-ghsa-5jqq-p5jq-4ph6/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)

## Scoring disposition

Cn-1, Cn-2 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-39xr-fv37-m88f (published 2026-12-15) states that in fastmcp and fastmcp-slim from 4.0.0a1 before 4.2.10, an MCP client can override query parameters and cookies that the operator configures on FastMCP's OpenAPI HTTP client, such as a tenant id scoping every upstream request, through an object-typed query or cookie parameter an operation declares: RequestDirector expands the object's caller-chosen keys into top-level query parameters or cookies, a key matching a client-configured parameter replaces the operator's value, and a key matching a hidden pinned tool parameter is sent as a second copy ahead of the pinned one. The advisory's threat model names as attacker an MCP client allowed to call the tool or a model acting on untrusted content. The reporter's local proof of concept, with output published in the advisory, shows an operator scoping requests to tenant acme and a caller receiving tenant globex's records in both the client-pinned and the hidden-parameter configuration. No deployment observation, exploitation or victim is published. The case is in scope because MCP tool arguments reach upstream request parameters outside those the operation declares and override operator-pinned values, the same class as the admitted FastMCP GHSA-6gh9-rqmj-453h record, whose recommended mitigation this advisory shows did not hold for query and cookie values. Tool calls escaping the operator's pinned request scope are routed to Cn-1, and cross-tenant reads with the integration's credentials to Cn-2, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with the reporter's local proof of concept, together with a fix release, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. Keys chosen by the caller inside an object argument became top-level query parameters without a check against the operator's pinned value. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-39xr-fv37-m88f): GHSA-39xr-fv37-m88f (published 2026-12-15): Summary.
- **Reach:** Anyone. The threat model names a model acting on untrusted content as one possible attacker. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-39xr-fv37-m88f): GHSA-39xr-fv37-m88f: Threat model and boundary, Attacker item.
- **Impact:** Data or action. In the local test, a tool fixed to one tenant returned another tenant's records. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-39xr-fv37-m88f): GHSA-39xr-fv37-m88f: Proof of concept, output lines (a) and (b).
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-39xr-fv37-m88f — OpenAPI object parameters let an MCP client override tenant and other values pinned on the HTTP client (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-39xr-fv37-m88f)
- [PrefectHQ/fastmcp pull request 7371 — openapi: check the keys of object query and cookie arguments (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7371)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
