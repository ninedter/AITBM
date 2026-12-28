# FastMCP 4.x keyed per-user session state and uploaded files by the token's subject, so with an identity provider that omits the sub claim every user of a client shared one principal and could read or overwrite each other's state and files

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a server built with fastmcp or fastmcp-slim 4.0.0 to before 4.2.9 that uses UserSession, the FileUpload provider or other principal-scoped storage behind an identity provider that issues access tokens without a sub claim, with several users connecting through one client. No deployment, identity provider, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, exploitation or victim is stated, and the advisory names no identity provider that omits sub. The ID-JAG issuer-merging advisory (GHSA-4wv4-fj64-gpmg), published the same day, concerns tokens that do carry a subject and is a separate record, as are the other FastMCP advisories. The fixed release is not independently tested.

## Observation

The PrefectHQ/fastmcp repository security advisory GHSA-g3qv-ccc3-7v63 (published 2026-12-12, severity high, CWE-863) states that FastMCP keys per-user state, namely UserSession, the built-in FileUpload store and other principal-scoped storage, by the token's (client_id, iss, sub). Some identity providers issue access tokens without a sub claim, so every user of one client got the same principal and shared that state; with such a provider one user could read or overwrite another user's session state and uploaded files. The fix in 4.2.9 (pull request 7258) keys a token without a subject to a digest of the token itself, isolating its state to that token. FastMCP's documentation describes UserSession as per-user state injected into tools and keyed to the authenticated user, and describes uploaded files as listed and read by the model through model-visible tools. No CVE is listed.

### Observed or reported sequence

1. A FastMCP 4.x server uses UserSession or FileUpload behind an identity provider that issues access tokens without a sub claim, and several users connect through one client, as the advisory describes.
2. FastMCP derives the same (client_id, iss, sub) principal for each of those users, so they share one state bucket.
3. One user reads or overwrites another user's session state or uploaded files, which the server's tools return to the client and, for FileUpload, to the model through its read tools.

### Controls reported as holding

- None observed. The advisory lists 4.2.9 as fixed and gives workarounds (configure the identity provider to include sub in access tokens, or use a token verifier that supplies a subject); none was independently tested.

## Related records

- Related record: [fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg](../fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg/README.md)
- Related record: [surrealdb-mcp-session-hijack-boundsubject-collision-cve-2026-121419](../surrealdb-mcp-session-hijack-boundsubject-collision-cve-2026-121419/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)
- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)
- Related record: [fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4](../fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp repository advisory GHSA-g3qv-ccc3-7v63 (published 2026-12-12, severity high, no CVE listed) states that FastMCP 4.0.0 to before 4.2.9 keys per-user state (UserSession, the built-in FileUpload store and other principal-scoped storage) by the token's (client_id, iss, sub), and that because some identity providers issue access tokens without a sub claim, every user of one client got the same principal and shared that state, so one user could read or overwrite another user's session state and uploaded files. The case is in scope because that state is read and written for a principal who is not authorised and enters a model's active context: FastMCP's File Upload documentation states the model lists and reads uploaded files through model-visible tools, and its Session State documentation describes UserSession as the per-user state tools keep between calls. The boundary is routed to Cn-5 (identity binding of MCP session state), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-13) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate route admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory, even with the project's own test results, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. State is meant to be separate for each user, but the key used the token's subject without handling a missing one, so all users of a client shared one identity. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-g3qv-ccc3-7v63): GHSA-g3qv-ccc3-7v63 (published 2026-12-12): Summary section, both sentences.
- **Reach:** Account or added item. The person who reads the state is another signed-in user of the same client, behind an identity provider that omits the subject claim. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-g3qv-ccc3-7v63): GHSA-g3qv-ccc3-7v63 (published 2026-12-12): Summary section, both sentences.
- **Impact:** Data or action. One user could read or overwrite another user's session state and uploaded files. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-g3qv-ccc3-7v63): GHSA-g3qv-ccc3-7v63: Impact section; Fix section; package and version fields; CVE ID field.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-g3qv-ccc3-7v63 — Tokens without a subject shared principal-scoped session state (published 2026-12-12)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-g3qv-ccc3-7v63)
- [FastMCP documentation — File Upload (FileUpload provider and its model-visible tools; accessed 2026-12-13)](https://gofastmcp.com/apps/providers/file-upload)
- [FastMCP documentation — Session State (UserSession per-user state; accessed 2026-12-13)](https://gofastmcp.com/servers/sessions)
- [PrefectHQ/fastmcp pull request 7258 — sessions: key subjectless tokens' principal to the access token (merged 2026-12-11)](https://github.com/PrefectHQ/fastmcp/pull/7258)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
