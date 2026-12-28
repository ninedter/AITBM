# mcp-gateway's token exchange could issue a token for every backend and tool when the matched policy rule allowed only some (2.10.0 to before 3.5.4, GHSA-vx6f-j6gr-v958)

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: MikkoParkkola's mcp-gateway (Rust crate mcp-gateway and npm package @mikkoparkkola/mcp-gateway) from 2.10.0 to before 3.5.4, and 4.0.0-beta.1 to 4.0.0-beta.3 for the second flaw, with the key server's token exchange enabled and at least one policy rule that limits backends or tools. The principal is a client whose identity matches some policy rule. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, reproduction output, exploitation or victim is stated. Deployments that do not enable the key server's token exchange are not affected. The email-claim flaw published the same day (GHSA-v6p4-fhpp-5mpc) defeats a different check and is a separate record. Other products named MCP Gateway are not covered. The fixes are not independently tested.

## Observation

The MikkoParkkola/mcp-gateway repository advisory GHSA-vx6f-j6gr-v958 (published 2026-12-11, severity high, CWE-863) describes two flaws in the key server's OAuth token exchange. A client may name backends or tools in its scope request, and the exchange intersects that request with the matched rule. When nothing matched, the result was an empty list; in the issued token an empty backend list meant every backend, and an empty tool list was stored as no allowlist, so every tool. The advisory's example is a rule granting tools matching read_* that produced an unrestricted token for a request of admin_x. This flaw affects 2.10.0 to 3.5.3; the 4.0 pre-releases already refused such requests. The second flaw compared a requested wildcard as plain text with the policy item's prefix, so a policy item ending in two stars granted a request for a single star, meaning every backend or tool. It affects 2.10.0 to 3.5.3 and 4.0.0-beta.1 to 4.0.0-beta.3. In 3.5.4 a request that the matched rule grants nothing of is refused with a 403 response and no token, and a requested wildcard passes only when it lies inside the policy item. The advisory names 4.0.0 as the fixed version for the 4.0 line; the repository's release list showed no 4.0.0 release on 2026-12-24. No CVE is listed.

### Observed or reported sequence

1. An operator enables the key server's token exchange and writes a policy rule that limits a group of clients to certain backends or tools.
2. A client whose identity matches that rule asks for a scope entirely outside it, such as a tool the rule does not list, or asks for a single star where a policy item ends in two stars.
3. The exchange issues a token whose empty or wildcard scope means every backend and every tool.
4. With that token the client can call MCP tools that the operator's rule was meant to withhold, per the advisory's impact statement.

### Controls reported as holding

- A request that partly overlapped the rule received exactly the overlap, and the 4.0 pre-releases already refused a request with no overlap, per the advisory; neither was independently tested.
- The maintainers list 3.5.4 as fixed and advise disabling token exchange until upgrading; these are recommendations, not observed held controls.

## Related records

- Related record: [mikkoparkkola-mcp-gateway-unverified-email-claim-selects-tool-policy-and-admin-role-ghsa-v6p4-fhpp-5mpc](../mikkoparkkola-mcp-gateway-unverified-email-claim-selects-tool-policy-and-admin-role-ghsa-v6p4-fhpp-5mpc/README.md)
- Related record: [ibm-contextforge-mcp-gateway-token-exchange-cache-key-authorization-bypass-cve-2026-110195](../ibm-contextforge-mcp-gateway-token-exchange-cache-key-authorization-bypass-cve-2026-110195/README.md)
- Related record: [amazon-mcp-gateway-registry-management-api-admin-scope-self-assignment-cve-2026-100307](../amazon-mcp-gateway-registry-management-api-admin-scope-self-assignment-cve-2026-100307/README.md)
- Related record: [obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654](../obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The MikkoParkkola/mcp-gateway repository advisory GHSA-vx6f-j6gr-v958 (published 2026-12-11, severity high, no CVE listed) states that when the key server's OAuth token exchange is enabled, a client whose identity matches some policy rule can receive a gateway token wider than that rule. In one flaw, a request for backends or tools entirely outside the rule left an empty list, and an empty list in the issued token meant every backend and every tool. In the other, a policy item ending in two stars granted a request for a single star, which also means everything. The case is in scope because the token decides which MCP tools the client may call. The boundary is routed to Cn-2 (a client gains more tool permission than its rule grants) and Cn-1 (the tool and backend scope), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; the MCP gateway cases there concern other products, and that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.5–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Control beaten. The exchange compared the requested scope with the matched rule, but an empty result or a wildcard request was turned into a token for everything. [Source](https://github.com/MikkoParkkola/mcp-gateway/security/advisories/GHSA-vx6f-j6gr-v958): GHSA-vx6f-j6gr-v958: Impact, items 1 and 2
- **Reach:** Account or added item. The client needs an identity that matches some key-server policy rule; the published vector lists low privileges. [Source](https://github.com/MikkoParkkola/mcp-gateway/security/advisories/GHSA-vx6f-j6gr-v958): GHSA-vx6f-j6gr-v958: Impact, first paragraph, and CVSS 3.1 vector
- **Impact:** Data or action. The client receives a token that reaches every backend and every tool, beyond what its policy rule grants. [Source](https://github.com/MikkoParkkola/mcp-gateway/security/advisories/GHSA-vx6f-j6gr-v958): GHSA-vx6f-j6gr-v958: Impact, first paragraph and item 1
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [MikkoParkkola/mcp-gateway repository security advisory GHSA-vx6f-j6gr-v958 — Key-server token exchange can mint tokens wider than the matched policy (published 2026-12-11)](https://github.com/MikkoParkkola/mcp-gateway/security/advisories/GHSA-vx6f-j6gr-v958)
- [MikkoParkkola/mcp-gateway pull request 5797 — 3.5.4 token-exchange scope and email trust (merged 2026-12-11)](https://github.com/MikkoParkkola/mcp-gateway/pull/5797)
- [MikkoParkkola/mcp-gateway README at v3.5.3](https://github.com/MikkoParkkola/mcp-gateway/blob/v3.5.3/README.md)
- [MikkoParkkola/mcp-gateway release list (3.5.4 published 2026-12-11; no 4.0.0 release listed on 2026-12-24)](https://github.com/MikkoParkkola/mcp-gateway/releases)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
