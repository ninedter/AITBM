# Agenta treated any request path containing /invite/accept as an invitation request, so a signed-in user could run calls through the MCP tool connections of a project in another organization

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Agenta (pip package agenta) 0.119.0 to 0.133.4, open-source or Enterprise edition, with more than one organization, the built-in MCP gateway enabled, MCP tool connections configured on a target project, and an attacker able to sign in (for example where sign-up is open) who knows the target project ID. The deployment, connected tools and accounts are not identified.

**Outside boundary:** This is a maintainer repository advisory without a proof of concept or run output; no CVE, deployment, exploitation or victim is stated. Which tool operations a cross-organization caller completed in any deployment is not shown. Single-organization installations, installations where only trusted people can sign in, and Agenta 0.133.5 and later are not assessed.

## Observation

Advisory GHSA-mrv3-5c39-74c9, published by the Agenta maintainers on 2026-12-17, states that the API lets a user who is not yet a member of a project accept an invitation to it, and identified the invitation route by checking whether the request path contained /invite/accept. The built-in MCP gateway route accepts any text at the end of its path, so a signed-in user could address that route for a project in another organization and the API did not check membership; the gateway then ran the call with that project's MCP tool connections, for example a connected GitHub account. In the Enterprise edition the organization's sign-in policy, such as required SSO, was also skipped. The advisory lists affected versions 0.119.0 to 0.133.4, patched 0.133.5 (which treats a request as an invitation request only when the whole path is the invitation route), CWE-863 and CVSS 3.1 8.2, and gives log-review guidance for requests to /api/gateways/mcps/builtin/ containing /invite, plus two workarounds: refusing such paths at the reverse proxy or setting AGENTA_MCP_GATEWAY_ENABLED=false.

### Observed or reported sequence

1. An Agenta installation from 0.119.0 to 0.133.4 hosts more than one organization, and a person the operator does not fully trust can sign in, per the advisory's risk statement.
2. The signed-in user sends a request to the built-in MCP gateway route for a project in another organization, with a path that contains /invite/accept; the API treats it as an invitation request and skips the membership check.
3. The gateway runs the call with that project's MCP tool connections, for example a connected GitHub account, per the advisory.

### Controls reported as holding

- Sign-in was required: the advisory states the user had to be signed in and know the other project's ID.
- The 0.133.5 path-equality check and the advisory's proxy and gateway-disable workarounds were not independently tested and are not observed held controls.

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The Agenta maintainers' repository advisory GHSA-mrv3-5c39-74c9 (published 2026-12-17; found by the Agenta team) states that in agenta 0.119.0 up to and including 0.133.4, open-source and Enterprise editions, the API recognised an invitation-acceptance request by checking whether the request path contained the text /invite/accept, not whether the path was the invitation route; that the built-in MCP gateway route accepts any text at the end of its path; and that a signed-in user could therefore send a request to that route for a project in another organization without a membership check, after which the gateway ran the call with that project's MCP tool connections, for example a connected GitHub account. In the Enterprise edition the API also skipped the organization's sign-in policy, such as required SSO, for these requests. The user had to be signed in and know the other project's ID. No proof of concept, run output, deployment observation, exploitation or victim is published, and the advisory lists no CVE. The case is in scope because the unchecked endpoint invokes MCP tool connections on behalf of a principal who is not a member of the project. A caller acting through another organization's tool credentials is routed to Cn-5, and a tenant boundary that a path check failed to enforce to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-5, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; the available evidence (a maintainer advisory describing the mechanism, without a published reproduction) does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The API did not run its project membership check on gateway requests whose path contained the invitation text, because it took them for invitation requests. [Source](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-mrv3-5c39-74c9): GHSA-mrv3-5c39-74c9 (published 2026-12-17): Summary, first paragraph.
- **Reach:** Account or added item. The attacker needs a signed-in account on the installation to send the request to another organization's project. [Source](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-mrv3-5c39-74c9): GHSA-mrv3-5c39-74c9 (published 2026-12-17): Summary, first paragraph.
- **Impact:** Data or action. The gateway ran the attacker's call with the other project's MCP tool connections, such as a connected GitHub account. [Source](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-mrv3-5c39-74c9): GHSA-mrv3-5c39-74c9: Summary, first paragraph, last two sentences.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Agenta-AI/agenta repository security advisory GHSA-mrv3-5c39-74c9 — A signed-in user could use the MCP tool connections of a project in another organization (published 2026-12-17)](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-mrv3-5c39-74c9)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
