# fastmcp-tasks submitted a task-mode tool call from the parent server before it reached a mounted child server, so the child's AuthMiddleware never ran and a client could run tools the child would have refused

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a FastMCP parent server that mounts one or more child servers, with fastmcp-tasks 4.0.0 to before 4.2.9 and task-enabled tools on a mounted server whose authorization is enforced by that server's own middleware, such as AuthMiddleware. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** These are maintainer repository advisories; no CVE, reproduction run, exploitation or victim is stated. GHSA-c9jv-cqx3-hjv6 states that servers that do not mount other servers, or do not use the tasks extension, are not affected, and the bypass reaches only task-enabled tools. The other FastMCP advisories published the same day and the earlier M2M issuer-binding advisory are separate records. The follow-up advisory GHSA-rr78-9cpj-xghq covers later fastmcp-tasks versions and the 3.x line; it is recorded as further evidence on the same task-submission checks and does not change the assessed configuration. The fixed releases are not independently tested.

## Observation

The PrefectHQ/fastmcp repository security advisory GHSA-c9jv-cqx3-hjv6 (published 2026-12-12, severity high, CWE-862) states that with the tasks extension a tools/call that asked to run as a task was submitted from the parent server before the call reached a mounted child server. The child's middleware never ran for that call, so a child protected by AuthMiddleware, or any other middleware, refused the call in the foreground but ran it when the client asked for a task. A client allowed to call the parent server could run any task-enabled tool on a mounted server whose middleware would have rejected it, bypassing that server's authorization checks. The fix in fastmcp-tasks 4.2.9 (pull request 7254) runs task submission inside every mount level's middleware chain, so a tasked call is checked exactly like a foreground one. No CVE is listed. A follow-up repository advisory, GHSA-rr78-9cpj-xghq (published 2026-12-22, severity high, CWE-693 and CWE-863), covers three remaining problems with background tasks on mounted servers. On 4.x, a mounted tool that the parent server renamed or transformed was submitted as a task without running the mounted server's middleware, including AuthMiddleware; and when a mounted server had several versions of a tool, its AuthMiddleware could approve the version visible to the caller while the task ran a newer version hidden from them. On 4.x and 3.x, when two task-enabled tools had the same name, the task was checked against the first and ran the last. The advisory states that a caller with access to the parent server could run a protected tool and read its result, and that auth= set on the tool itself was still enforced for the first two problems but not for the third. It lists fastmcp-tasks 4.2.11, and fastmcp and fastmcp-slim 3.4.17, as fixed, with a task now going through the same middleware, tool version and name lookup as a direct call. It lists no CVE and publishes no reproduction.

### Observed or reported sequence

1. A FastMCP parent server mounts a child server whose tools are protected by the child's own AuthMiddleware, with the tasks extension enabled and task-enabled tools on the child, as the advisory describes.
2. A client permitted to call the parent sends a tools/call for a child tool and asks for it to run as a task.
3. The parent submits the task before the call reaches the child, so the child's middleware does not run and the tool executes despite the child's authorization rules.
4. Follow-up variants (GHSA-rr78-9cpj-xghq, fastmcp-tasks before 4.2.11): the client asks for a task on a mounted tool that the parent renamed or transformed, on a tool with a newer hidden version, or on a name shared by two task-enabled tools, and the task runs without the mounted server's middleware or runs a different tool or version than the one that was checked.

### Controls reported as holding

- None observed. The advisory states that the child's middleware applied to foreground calls but not to task submissions, lists fastmcp-tasks 4.2.9 as fixed and gives workarounds (put authorization middleware on the parent server, or disable task support for tools on mounted servers); none was independently tested. GHSA-rr78-9cpj-xghq states that auth= set on the tool itself was still enforced for renamed or transformed tools and for tool versions, but not for shared names, and that mounting servers with a namespace avoids the shared-name problem; these are maintainer statements, not observed controls.

## Related records

- Related record: [bigcommerce-api-mcp-sse-routes-skipped-auth-token-store-data-tools-cve-2026-138034](../bigcommerce-api-mcp-sse-routes-skipped-auth-token-store-data-tools-cve-2026-138034/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)
- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg](../fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)
- Related record: [fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4](../fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp repository advisory GHSA-c9jv-cqx3-hjv6 (published 2026-12-12, severity high, no CVE listed) states that with the tasks extension a tools/call that asked to run as a task was submitted from the parent server before the call reached a mounted child server, so the child's middleware never ran for that call: a child protected by AuthMiddleware, or any other middleware, refused the call in the foreground but ran it when the client asked for a task. A client allowed to call the parent server could therefore run any task-enabled tool on a mounted server whose middleware would have rejected it. A follow-up advisory, GHSA-rr78-9cpj-xghq (published 2026-12-22, severity high, no CVE listed), reports three problems that remained until fastmcp-tasks 4.2.11: a renamed or transformed tool still skipped the mounted server's middleware, AuthMiddleware could approve one version of a tool while the task ran a newer hidden version, and with two task-enabled tools of one name the task was checked against the first but ran the last; the last problem also affects the 3.x line before 3.4.17. The case is in scope because the bypassed check gates MCP tool execution, and because the defect sits on the MCP tool surface. The boundary is routed to Cn-2 (authorization bypass through an alternate execution path) and Cn-1 (the mounted server's tool permissions), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-13) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with no published reproduction or observed run do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The child server's authorization middleware checked foreground calls but never ran when the client asked for the same call as a task. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c9jv-cqx3-hjv6): GHSA-c9jv-cqx3-hjv6 (published 2026-12-12): Summary section, both sentences.
- **Reach:** Account or added item. The attacker must be a client that is already allowed to call the parent server. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c9jv-cqx3-hjv6): GHSA-c9jv-cqx3-hjv6: Impact section, both sentences.
- **Impact:** Data or action. The client could run any task-enabled tool on a mounted server that would otherwise have refused the call. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c9jv-cqx3-hjv6): GHSA-c9jv-cqx3-hjv6: Impact section, both sentences.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-c9jv-cqx3-hjv6 — Tasks on a mounted server skipped that server's middleware, including AuthMiddleware (published 2026-12-12)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c9jv-cqx3-hjv6)
- [PrefectHQ/fastmcp repository security advisory GHSA-rr78-9cpj-xghq — Background tasks can bypass a mounted server's middleware or run the wrong tool (published 2026-12-22)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-rr78-9cpj-xghq)
- [PrefectHQ/fastmcp pull request 7254 — tasks: run mounted servers' middleware around task submission (merged 2026-12-11)](https://github.com/PrefectHQ/fastmcp/pull/7254)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
