# Odysseus left seven read-only model-serving tools off the list of tools blocked for ordinary users, so a non-admin's agent could read administrator serving data and make the server open SSH connections to a chosen host

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a multi-user Odysseus deployment with the Cookbook or model-serving features and their agent tools enabled, versions 1.0.3 and earlier (GHSA-w37c-59cw-264q) or 1.0.1 to 1.0.3 (GHSA-pj42-fq5j-7r6f). The principal is the agent of a signed-in user who is not an administrator. No deployment, organisation or model is identified.

**Outside boundary:** No exploitation or victim is stated. The affected tools are described as read-only; starting, stopping or downloading models was already blocked for non-admins in the same lists. Separate Odysseus advisories about hardware-probe routes and other SSH or request-forgery paths concern direct routes and other checks and are not part of this record. The fixed build is not independently tested.

## Observation

Two odysseus-dev/odysseus repository security advisories published on 2026-12-16 describe one gap in how the product limits an ordinary user's agent. GHSA-pj42-fq5j-7r6f (Moderate, CWE-269 and CWE-862; affected 1.0.1 to 1.0.3) states that seven read-only model-serving observability tools, including tail_serve_output, were omitted from the non-admin tool gates, so non-admin agents could invoke administrator-only Cookbook endpoints via the internal tool token. GHSA-w37c-59cw-264q (Moderate, CWE-862 and CWE-918; affected 1.0.3 and earlier) states that seven Cookbook agent tools, including list_cached_models, were omitted from NON_ADMIN_BLOCKED_TOOLS and _ADMIN_TOOLS, so non-admin agents could trigger outbound SSH connections and read administrator model-serving state. Common to both are the missing tool names, the non-admin agent and the listed fix commit 4a96173; they differ in the example tool, the stated impact, the lower version bound and the additional fix commits. The fix in pull request 6353 names seven tools that include both examples and explains that list_cached_models passes a caller-chosen host to a route that connects over SSH. Both advisories list 1.0.4-dev.s1 as patched. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. A non-admin user of a multi-user Odysseus deployment asks the agent to use a Cookbook tool such as tail_serve_output or list_cached_models, as the reporter's issue describes.
2. The tool is missing from both lists of tools blocked for non-admins, so the agent runs it.
3. The tool calls an administrator-only route over the internal loopback with the process-wide token, and the route accepts the token without checking which user's agent made the call.
4. The agent returns administrator serving data, or, with list_cached_models and a chosen host, the server opens an SSH connection to that host.

### Controls reported as holding

- None observed for the seven tools. The same block lists already named the tools that start, stop and download models. Both advisories list 1.0.4-dev.s1 as patched and advise restricting Cookbook tools for non-admin sessions until upgrading; this was not independently tested.

## Related records

- Related record: [odysseus-unreserved-internal-tool-username-assumes-agent-tool-identity-admin-ghsa-37jx-7fv2-mfmj](../odysseus-unreserved-internal-tool-username-assumes-agent-tool-identity-admin-ghsa-37jx-7fv2-mfmj/README.md)
- Related record: [odysseus-disabled-mcp-tools-run-by-qualified-name-ghsa-c5c3-83q4-vqqj](../odysseus-disabled-mcp-tools-run-by-qualified-name-ghsa-c5c3-83q4-vqqj/README.md)
- Related record: [odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5](../odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5/README.md)
- Related record: [hermes-agent-messaging-gateway-goal-gate-add-non-admin-host-shell-command-cve-2026-144411](../hermes-agent-messaging-gateway-goal-gate-add-non-admin-host-shell-command-cve-2026-144411/README.md)
- Related record: [litellm-proxy-non-admin-key-opt-out-of-default-on-guardrails-ghsa-hhhc-pw35-9c3m](../litellm-proxy-non-admin-key-opt-out-of-default-on-guardrails-ghsa-hhhc-pw35-9c3m/README.md)
- Related record: [google-mcp-toolbox-tool-level-authorized-override-unauthenticated-privileged-tool-execution-cve-2026-115487](../google-mcp-toolbox-tool-level-authorized-override-unauthenticated-privileged-tool-execution-cve-2026-115487/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. Two odysseus-dev/odysseus repository advisories published 2026-12-16 (both severity Moderate, no CVE listed) describe the same missing check. GHSA-pj42-fq5j-7r6f states that seven read-only model-serving observability tools, including tail_serve_output, were left out of the non-admin tool gates, so non-admin agents could invoke administrator-only Cookbook endpoints through the internal tool token. GHSA-w37c-59cw-264q states that seven Cookbook agent tools, including list_cached_models, were left out of the two block lists, so non-admin agents could trigger outbound SSH connections and read administrator model-serving state. They are one record because the control, the principal and the path are the same. The case is in scope because the missing check gates agent tool use. The boundary is routed to Cn-2 (a non-admin's agent gaining administrator reach) and Cn-1 (the agent's permitted tools and hosts), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories and a reporter's issue with no published run output does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.8–6.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Non-administrator tool calls were gated by block lists, but seven Cookbook tools were missing from both lists, so the gate let them through. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-w37c-59cw-264q): Summary
- **Reach:** Account or added item. The caller is the agent of a signed-in non-administrator user on a multi-user deployment with Cookbook or model-serving features enabled. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-pj42-fq5j-7r6f): Summary; Affected Configurations and Versions
- **Impact:** Data or action. Non-administrator agents could read administrator model-serving state and make the server open outbound SSH connections. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-w37c-59cw-264q): Summary
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [odysseus-dev/odysseus repository security advisory GHSA-pj42-fq5j-7r6f — Model-serving observability tools are missing from both non-admin gates (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-pj42-fq5j-7r6f)
- [odysseus-dev/odysseus repository security advisory GHSA-w37c-59cw-264q — Missing Authorization and Server-Side Request Forgery (SSRF) (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-w37c-59cw-264q)
- [odysseus-dev/odysseus issue 6350 — Read-only Cookbook agent tools bypass the non-admin tool policy (opened 2026-09-18)](https://github.com/odysseus-dev/odysseus/issues/6350)
- [odysseus-dev/odysseus pull request 6353 — fix(security): block read-only cookbook tools for non-admin owners (merged 2026-10-26)](https://github.com/odysseus-dev/odysseus/pull/6353)
- [odysseus-dev/odysseus src/tool_security.py at main commit 9d0d372 — NON_ADMIN_BLOCKED_TOOLS (2026-10-25)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/src/tool_security.py#L45-L82)
- [odysseus-dev/odysseus THREAT_MODEL.md at main commit 9d0d372 — Roles and Capabilities; Internal Tool Loopback (2026-10-25)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/THREAT_MODEL.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
