# FastMCP OpenAPI tools expanded an object passed for a string parameter into extra upstream query and cookie parameters, letting a caller add parameters or override operator-pinned values such as a tenant or user id

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a server built with fastmcp 3.2.0 to before 3.4.14 or 4.0.0 to before 4.2.9 (fastmcp-slim 3.3.0b1 to before 3.4.14 or 4.0.0 to before 4.2.9) exposing tools generated from an OpenAPI specification whose operations declare exploded form-style query parameters, or on 4.x cookie parameters, of a non-object type, including tools where a transform hides and pins a parameter. No deployment, upstream API, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, reproduction run, exploitation or victim is stated. Whether any upstream API relied on a pinned tenant or user parameter for authorisation, and how it resolves a duplicated parameter, are not stated. The other FastMCP advisories published the same day and the earlier M2M issuer-binding advisory are separate records. The fixed releases are not independently tested.

## Observation

The PrefectHQ/fastmcp repository security advisory GHSA-6gh9-rqmj-453h (published 2026-12-12, severity moderate, CWE-88) states that OpenAPI tools serialized exploded form-style query parameters, and on 4.x cookie parameters, by expanding an object value into one parameter per property, deciding from the runtime value rather than the declared schema. An object passed for a parameter declared as a string therefore reached the upstream API as parameters the operation never declared, or as a second copy of a parameter that a tool transform hides and pins. A client calling an OpenAPI tool could add arbitrary query parameters to the upstream request, or override a value the server operator pinned, such as a tenant or user id; strict input validation did not prevent this on 4.x. The fix in 4.2.9 (pull request 7259) and 3.4.14 (pull request 7262) rejects an object argument for a path, query, header or cookie parameter whose schema does not admit objects. No CVE is listed.

### Observed or reported sequence

1. An operator exposes an upstream web API through FastMCP tools generated from its OpenAPI specification, optionally hiding and pinning a parameter such as a tenant or user id with a tool transform, as the advisory describes.
2. A client calling the tool passes an object where the schema declares a string for an exploded form-style query parameter, or on 4.x a cookie parameter.
3. FastMCP expands the object into one upstream parameter per property, adding parameters the operation never declared or a second copy of the pinned parameter to the request it sends to the upstream API.

### Controls reported as holding

- None observed. The advisory lists 4.2.9 and 3.4.14 as fixed and gives workarounds (pin sensitive upstream values on the HTTP client or in headers rather than as hidden tool parameters; on 3.x, enable strict_input_validation); none was independently tested.

## Related records

- Related record: [apache-apisix-mcp-endpoint-undeclared-route-proxy-cve-2026-124726](../apache-apisix-mcp-endpoint-undeclared-route-proxy-cve-2026-124726/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)
- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg](../fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)
- Related record: [fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4](../fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp repository advisory GHSA-6gh9-rqmj-453h (published 2026-12-12, severity moderate, no CVE listed) states that OpenAPI tools serialized exploded form-style query parameters, and on 4.x cookie parameters, by expanding an object value into one parameter per property, deciding from the runtime value rather than the declared schema, so an object passed for a parameter declared as a string reached the upstream API as parameters the operation never declared, or as a second copy of a parameter that a tool transform hides and pins. A client calling an OpenAPI tool could add arbitrary query parameters to the upstream request or override a value the server operator pinned, such as a tenant or user id, and strict input validation did not prevent this on 4.x. The case is in scope because the MCP tool surface is the AI component on the failure path, and tool arguments reach upstream API requests outside the tool's declared schema and pinned values; the same principle covers file, process and repository operations, and this record applies it to upstream API parameters. The boundary is routed to Cn-1 (tool-parameter tampering beyond the tool's authorised scope) and Cn-2 (override of an operator-pinned identity value), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-13) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9 (range 3.9–6.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. Parameters were expanded from the runtime value instead of the declared schema, so an object got around the declared type and the operator's hidden, pinned value. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6gh9-rqmj-453h): GHSA-6gh9-rqmj-453h (published 2026-12-12): Summary section, both sentences.
- **Reach:** Not stated. The advisory says a client calling an OpenAPI tool can do this, but does not say what access that client needs. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6gh9-rqmj-453h): GHSA-6gh9-rqmj-453h: Impact section, both sentences.
- **Impact:** Data or action. The caller could add arbitrary query parameters to the upstream request or override an operator-pinned value such as a tenant or user id. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6gh9-rqmj-453h): GHSA-6gh9-rqmj-453h: Impact section, both sentences.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-6gh9-rqmj-453h — OpenAPI tools expanded an object argument for a string parameter into extra query and cookie parameters (published 2026-12-12)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6gh9-rqmj-453h)
- [PrefectHQ/fastmcp pull request 7262 — [3.x] openapi: reject object arguments for parameters whose schema excludes objects (merged 2026-12-11)](https://github.com/PrefectHQ/fastmcp/pull/7262)
- [PrefectHQ/fastmcp pull request 7259 — openapi: reject object arguments for parameters whose schema excludes objects (merged 2026-12-11)](https://github.com/PrefectHQ/fastmcp/pull/7259)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
