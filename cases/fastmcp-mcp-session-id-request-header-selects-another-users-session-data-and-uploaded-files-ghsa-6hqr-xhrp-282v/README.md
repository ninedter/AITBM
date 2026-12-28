# FastMCP 4.1.2 to before 4.2.11 used the client's Mcp-Session-Id header as the session id without tying it to the caller, so on stateless HTTP or SSE servers one signed-in user could work in another user's session data and uploaded files (GHSA-6hqr-xhrp-282v)

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a server built with fastmcp or fastmcp-slim 4.1.2 to before 4.2.11 that uses authentication with tokens that carry a subject, runs with stateless_http=True or offers an SSE endpoint, and uses session-scoped data such as the FileUpload app or per-session visibility rules. The attacker is another authenticated user of the same server who knows the victim's client id, token issuer and subject; the key derived from these values holds the data of clients on the 2026-07-28 version of the MCP protocol. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, reproduction run, exploitation or victim is stated. stateless_http=True is not the default. On the default stateful HTTP setup the advisory describes a smaller effect only: a user who already knows another session's id could read and overwrite that session's ctx.get_state and ctx.set_state data. The 3.x line is stated as not affected. The other FastMCP advisories are separate records. The fixed release was not independently tested.

## Observation

The PrefectHQ/fastmcp repository security advisory GHSA-6hqr-xhrp-282v, published on December 22, 2026 with severity high and crediting deepakrbharadwaj as reporter, states that on servers that combine authentication with stateless HTTP or SSE, an authenticated user could send a chosen Mcp-Session-Id header and work in another user's session data. When the server had not issued a session id, FastMCP took the header value as the session id without tying it to the caller. Per-user data for clients on the 2026-07-28 version of the MCP protocol was kept in the same namespace under a key derived from the user's client id, token issuer and subject. The advisory notes that none of these values is secret. A user who knew them could list, read and overwrite the other user's files in the default FileUpload storage and add files to it, and could read and change that user's visibility rules and so call tools that were enabled only for that user. FastMCP's documentation describes uploaded files as listed and read by the model through model-visible tools. The advisory lists fastmcp and fastmcp-slim 4.1.2 to before 4.2.11 as affected; version 4.2.11, released the same day, ties session data to the authenticated user when the session id comes from the client. No CVE is listed.

### Observed or reported sequence

1. A FastMCP server uses authentication with stateless HTTP or an SSE endpoint and keeps session-scoped data, as the advisory describes.
2. Another authenticated user who knows the victim's client id, token issuer and subject works out the storage key and sends it in the Mcp-Session-Id header.
3. FastMCP treats that value as the caller's session id, so the caller reads or replaces the victim's uploaded files, or changes the victim's visibility rules and calls tools enabled only for the victim.

### Controls reported as holding

- None observed. The advisory says that authentication was still required and that the default stateful HTTP setup limits the effect to sessions whose id the attacker already knows. It lists 4.2.11 as fixed; this was not independently tested.

## Related records

- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg](../fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [surrealdb-mcp-session-hijack-boundsubject-collision-cve-2026-121419](../surrealdb-mcp-session-hijack-boundsubject-collision-cve-2026-121419/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp repository advisory GHSA-6hqr-xhrp-282v (published 2026-12-22, severity high, no CVE listed) states that when a connection had no session id issued by the server, FastMCP 4.1.2 to before 4.2.11 used the Mcp-Session-Id request header as the session id without tying it to the caller. Per-user data for clients on the 2026-07-28 version of the MCP protocol was stored under a key in the same namespace, derived from the user's client id, token issuer and subject, none of which is secret, so another authenticated user could work out the key and send it as a session id. That user could then list, read and overwrite files in the default FileUpload storage, and change the other user's visibility rules and so call tools enabled only for that user. The case is in scope because the exposed state feeds an AI context: FastMCP's File Upload documentation says the model lists and reads uploaded files through model-visible tools. The tools the other user had enabled are in scope as well. The missing link between session state and the caller's identity is routed to Cn-5, and the use of another user's enabled tools to Cn-2, as candidates only. The existing record on access tokens without a subject (GHSA-g3qv-ccc3-7v63) has a different cause: there the key itself was shared, while here the key is separate per user but a client could name it. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (FastMCP, Mcp-Session-Id, session id, session hijack); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. When the server had issued no session id, FastMCP accepted the client's session header as the session id without tying it to the authenticated caller. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6hqr-xhrp-282v): Details section
- **Reach:** Account or added item. The attacker must be an authenticated user of the same server who knows the victim's client id, token issuer and subject. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6hqr-xhrp-282v): Impact section, first sentence and the paragraph on requirements
- **Impact:** Data or action. Such a user could list, read and overwrite another user's uploaded files and change that user's visibility rules to call tools enabled only for that user. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6hqr-xhrp-282v): Impact section, two bullet points
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-6hqr-xhrp-282v — Client-supplied Mcp-Session-Id header can select another user's session data (published 2026-12-22)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6hqr-xhrp-282v)
- [FastMCP documentation — File Upload (FileUpload provider and its model-visible tools; accessed 2026-12-24)](https://gofastmcp.com/docs/apps/providers/file-upload)
- [FastMCP documentation — Component Visibility (per-session visibility rules; accessed 2026-12-24)](https://gofastmcp.com/docs/servers/visibility)
- [PrefectHQ/fastmcp release v4.2.11 (published 2026-12-22)](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.11)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
