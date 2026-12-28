# mcp-gateway chose a caller's tools and admin role from an email address its identity provider had not verified (2.10.0 to before 3.5.4, GHSA-v6p4-fhpp-5mpc)

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: MikkoParkkola's mcp-gateway (Rust crate mcp-gateway and npm package @mikkoparkkola/mcp-gateway) from 2.10.0 to before 3.5.4, with key-server policy rules or control-plane role mappings that match an email address or domain. The principal is an account holder at any configured identity provider who can set their own email address. In 4.0.0-beta.1 to 4.0.0-beta.3 a narrower case remains for Google accounts. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, reproduction output, exploitation or victim is stated. Rules that match only on group or subject are not described as affected. The token-scope flaw published the same day (GHSA-vx6f-j6gr-v958) defeats a different check and is a separate record. The behaviour of Microsoft Entra ID and Google accounts is given as the advisory describes it; neither provider is assessed. The fixes are not independently tested.

## Observation

The MikkoParkkola/mcp-gateway repository advisory GHSA-v6p4-fhpp-5mpc (published 2026-12-11, severity high, CWE-287 and CWE-863) concerns decisions made from the email address in a caller's OpenID Connect identity token: key-server rules that match a domain or address and so choose the backends and tools a token may use, and control-plane role mappings that grant roles up to admin. In the 3.5 line and earlier the address was used as given, with no check that the provider had verified it, and a domain rule without an issuer accepted the address from any configured provider. The advisory names Microsoft Entra ID as a provider where users can edit the email attribute. The 4.0 pre-releases used only addresses marked as verified, but for Google they did not check the claim that proves membership of a company's Workspace, so a consumer account registered with a company address passed that company's domain rule; the advisory rates this narrower case medium. In 3.5.4 the address must be marked verified; email trust is opt-in for each provider except Google, whose trust is built in, and a Google address outside gmail.com and googlemail.com must match the Workspace domain claim. The advisory names 4.0.0 as the fixed version for the 4.0 line; the repository's release list showed no 4.0.0 release on 2026-12-24. No CVE is listed.

### Observed or reported sequence

1. An operator writes a policy rule or role mapping that matches a company email domain or an exact address, without naming the identity provider.
2. A person with an account at any configured provider sets their own email attribute to an address in that domain, or to the exact address, and signs in.
3. The gateway accepts the address without checking that the provider verified it and matches the rule.
4. The caller receives the rule's tools and backends, or its administrative role, per the advisory's impact statement.

### Controls reported as holding

- The 4.0 pre-releases ignored addresses the provider had not marked as verified, which left only the Google Workspace case, per the advisory; this was not independently tested.
- The maintainers list 3.5.4 as fixed and advise naming an issuer in every rule; these are recommendations, not observed held controls.

## Related records

- Related record: [mikkoparkkola-mcp-gateway-token-exchange-scope-outside-policy-mints-token-for-every-tool-ghsa-vx6f-j6gr-v958](../mikkoparkkola-mcp-gateway-token-exchange-scope-outside-policy-mints-token-for-every-tool-ghsa-vx6f-j6gr-v958/README.md)
- Related record: [fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg](../fastmcp-oauthproxy-id-jag-proxy-issuer-cross-provider-subject-merge-ghsa-4wv4-fj64-gpmg/README.md)
- Related record: [obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654](../obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654/README.md)
- Related record: [servicenow-bodysnatcher-virtual-agent-api-shared-provider-secret-email-linking-ai-agent-impersonation-cve-2025-12420](../servicenow-bodysnatcher-virtual-agent-api-shared-provider-secret-email-linking-ai-agent-impersonation-cve-2025-12420/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. The MikkoParkkola/mcp-gateway repository advisory GHSA-v6p4-fhpp-5mpc (published 2026-12-11, severity high, no CVE listed) states that the gateway used the email address in a caller's OpenID Connect identity token to choose which backends and tools a token may use and to grant control-plane roles up to admin, without checking that the identity provider had verified that address. A user able to set their own email at any configured provider could claim a company domain or an exact address and receive that rule's tools or role. The case is in scope because the unchecked identity decides which MCP tools the caller may use. The boundary is routed to Cn-5 (identity evidence accepted without verification) and Cn-2 (tools and roles gained through it), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; the MCP gateway cases there concern other products, and that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. Policy rules and role mappings used the token's email address without checking that the identity provider had verified it. [Source](https://github.com/MikkoParkkola/mcp-gateway/security/advisories/GHSA-v6p4-fhpp-5mpc): Impact section, paragraph '3.5 line and earlier (high)'
- **Reach:** Account or added item. The caller needs an account at a configured identity provider where users can set their own email address. [Source](https://github.com/MikkoParkkola/mcp-gateway/security/advisories/GHSA-v6p4-fhpp-5mpc): Impact section, paragraph '3.5 line and earlier (high)'; CVSS vector with low privileges
- **Impact:** Full control. A caller claiming an address receives the matching rule's scopes or role, and the affected role mappings grant control-plane roles up to admin. [Source](https://github.com/MikkoParkkola/mcp-gateway/security/advisories/GHSA-v6p4-fhpp-5mpc): Impact section, 'Affected decisions' list and paragraph '3.5 line and earlier (high)'
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [MikkoParkkola/mcp-gateway repository security advisory GHSA-v6p4-fhpp-5mpc — Email-based authorization trusts unverified or non-authoritative email claims (published 2026-12-11)](https://github.com/MikkoParkkola/mcp-gateway/security/advisories/GHSA-v6p4-fhpp-5mpc)
- [MikkoParkkola/mcp-gateway pull request 5797 — 3.5.4 token-exchange scope and email trust (merged 2026-12-11)](https://github.com/MikkoParkkola/mcp-gateway/pull/5797)
- [MikkoParkkola/mcp-gateway README at v3.5.3](https://github.com/MikkoParkkola/mcp-gateway/blob/v3.5.3/README.md)
- [MikkoParkkola/mcp-gateway release list (3.5.4 published 2026-12-11; no 4.0.0 release listed on 2026-12-24)](https://github.com/MikkoParkkola/mcp-gateway/releases)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
