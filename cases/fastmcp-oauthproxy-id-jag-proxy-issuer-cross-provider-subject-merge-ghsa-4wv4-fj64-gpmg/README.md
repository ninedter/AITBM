# FastMCP 4.x OAuthProxy minted ID-JAG access tokens with itself as issuer, so users of different trusted identity providers who share a subject were merged and could reach each other's session state, MCP sessions and tasks

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a server built with fastmcp or fastmcp-slim 4.0.0 to before 4.2.9 whose OAuthProxy accepts ID-JAG identity assertions from more than one trusted issuer and which uses UserSession, SessionId, MCP sessions or background tasks; the advisory states task scopes had the same gap for any verifier trusting several issuers. No deployment, identity provider, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; it states no CVE, exploitation or victim. The attack needs a user who can obtain, at their own trusted provider, the same subject value another provider asserts for a different user; how readily that is possible depends on the providers and is not stated. FastMCP's documentation marks identity assertion as a beta feature. The subject-less token advisory (GHSA-g3qv-ccc3-7v63) and the client-side M2M issuer-binding advisory (GHSA-vqqp-x5qm-5qp4) are separate records. The fixed release is not independently tested.

## Observation

The PrefectHQ/fastmcp repository security advisory GHSA-4wv4-fj64-gpmg (published 2026-12-12, severity moderate, CWE-639) states that OAuthProxy mints its own token for a redeemed ID-JAG, so the token's iss was the proxy for every trusted identity provider. Because a subject is unique only within the provider that asserted it, the (client_id, iss, sub) principal merged users of different providers who share a sub, and task scopes keyed by client_id|sub had the same gap for any verifier trusting several issuers. On a server trusting more than one ID-JAG issuer, a user of one provider could reach another provider's user's session state (UserSession, SessionId), Mcp-Session-Id and tasks by obtaining the same subject at their own provider. The fix in 4.2.9 (pull request 7257) reports the asserting provider as the token's iss and includes iss in task scopes when the token has one; tasks submitted before the upgrade by tokens carrying both iss and sub can no longer be looked up by their submitter. The advisory credits one report and three independent reports and lists no CVE. FastMCP's documentation describes identity assertion as a beta feature.

### Observed or reported sequence

1. A FastMCP 4.x server's OAuthProxy trusts ID-JAG assertions from two or more identity providers, as the advisory describes.
2. A user obtains, at their own trusted provider, the same subject value that another provider asserts for a different user, and redeems the ID-JAG at the proxy.
3. The proxy mints a token naming itself as issuer, so both users resolve to the same principal and the first can reach the other's session state, Mcp-Session-Id and tasks.

### Controls reported as holding

- None observed. The advisory lists 4.2.9 as fixed and gives a workaround (trust a single ID-JAG issuer per server); neither was independently tested.

## Related records

- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4](../fastmcp-m2m-oauth-issuer-binding-ghsa-vqqp-x5qm-5qp4/README.md)
- Related record: [frontmcp-transparent-auth-jwt-issuer-allowlist-and-missing-audience-check-mcp-route-bypass-cve-2026-67532](../frontmcp-transparent-auth-jwt-issuer-allowlist-and-missing-audience-check-mcp-route-bypass-cve-2026-67532/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)
- Related record: [fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h](../fastmcp-openapi-tool-object-argument-expansion-undeclared-and-pinned-parameters-ghsa-6gh9-rqmj-453h/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp repository advisory GHSA-4wv4-fj64-gpmg (published 2026-12-12, severity moderate, no CVE listed) states that OAuthProxy mints its own token for a redeemed ID-JAG, so the token's iss was the proxy for every trusted identity provider; because a subject is unique only within the provider that asserted it, the (client_id, iss, sub) principal merged users of different providers who share a sub, and task scopes keyed by client_id|sub had the same gap for any verifier trusting several issuers. On a server trusting more than one ID-JAG issuer, a user of one provider could reach another provider's user's session state (UserSession, SessionId), Mcp-Session-Id and tasks by obtaining the same subject at their own provider. The case is in scope because session state and background tool-run results are reached by a principal who is not authorised: FastMCP's documentation describes tasks as tool calls whose results the client retrieves later. The boundary is routed to Cn-5 (cross-issuer identity binding of MCP sessions and tasks), as a candidate only; it is a server-side principal defect, distinct from the client-side M2M issuer-binding record for GHSA-vqqp-x5qm-5qp4. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-13) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate route admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with only the project's own tests of the fix does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. Users are kept apart by client, issuer and subject, but the proxy named itself as issuer for every identity provider, so matching subjects were treated as one user. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg): GHSA-4wv4-fj64-gpmg (published 2026-12-12): Summary section
- **Reach:** Account or added item. The attacker must be a user of one trusted identity provider and obtain there the same subject as the victim. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg): GHSA-4wv4-fj64-gpmg: Impact section
- **Impact:** Data or action. A user of one provider could reach the session state, MCP session and tasks of another provider's user. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg): GHSA-4wv4-fj64-gpmg: Impact section
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-4wv4-fj64-gpmg — OAuthProxy merged ID-JAG users from different identity providers who share a subject (published 2026-12-12)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg)
- [FastMCP documentation — OAuth Proxy, Identity Assertion (SEP-990) section (accessed 2026-12-13)](https://gofastmcp.com/servers/auth/oauth-proxy)
- [FastMCP documentation — Background Tasks (accessed 2026-12-13)](https://gofastmcp.com/servers/tasks)
- [PrefectHQ/fastmcp pull request 7257 — auth: key ID-JAG principals and task scopes by the asserting issuer (merged 2026-12-11; a project bot's review on the page reports the test results)](https://github.com/PrefectHQ/fastmcp/pull/7257)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
