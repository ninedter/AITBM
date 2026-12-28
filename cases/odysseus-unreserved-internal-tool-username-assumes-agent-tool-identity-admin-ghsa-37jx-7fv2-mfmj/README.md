# Odysseus did not reserve the username its agent uses for internal tool calls, so an account named internal-tool was treated as the tool identity and passed every administrator check

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a multi-user Odysseus deployment with authentication enabled (AUTH_ENABLED=true) where account registration or username changes are permitted, in builds that did not reserve the name internal-tool. The principal is a newly registered or renamed account. The advisory lists 1.0.2 to 1.0.3 as affected; the public source shows the name reserved from June 1, 2026, including at main commit 9d0d372. No deployment, organisation or model is identified.

**Outside boundary:** No exploitation, victim or reproduction run is stated. Single-user deployments with authentication disabled are outside the stated configuration. A separate advisory about clean-up of reserved usernames reopening first-run setup (GHSA-xwwf-f834-mq6h) and the username-reuse advisory (GHSA-x8ww-pc6r-w5xq) concern other account controls and are not part of this record. The fixed build is not independently tested.

## Observation

The odysseus-dev/odysseus repository security advisory GHSA-37jx-7fv2-mfmj (published 2026-12-16, severity Critical, CWE-78, CWE-266 and CWE-287) states that Odysseus did not reserve the internal loopback username internal-tool during user registration or account management, allowing a newly registered or renamed account to assume the internal tool identity and escalate to administrator privileges. The affected configuration is a multi-user deployment with authentication enabled where registration or username changes are permitted. The project's threat model explains the mechanism: agent tool calls reach administrator routes over an internal loopback, and the administrator check accepts the name internal-tool without checking the session user. The advisory lists 1.0.2 to 1.0.3 as affected and 1.0.4-dev.s1 as patched. The repository's history does not match that range: commit 470712f, dated June 1, 2026, describes the same escalation, says it reserved the name for creation and renaming, and added a regression test, and the code at main commit 9d0d372, which the advisory lists as affected, refuses the name in both functions. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. A multi-user Odysseus deployment has authentication enabled and lets people register accounts, or an account is renamed, as the advisory describes.
2. A new or renamed account takes the name internal-tool, which the product also uses for its agent's internal tool calls.
3. The administrator check sees that name as the current user, treats the request as the agent's tool loopback and grants administrator access.

### Controls reported as holding

- None observed. The advisory lists 1.0.4-dev.s1 as patched and advises disabling open registration and auditing accounts for reserved names. The repository source shows creation and renaming refusing the name from June 1, 2026 onward. Neither was independently tested.

## Related records

- Related record: [odysseus-cookbook-read-tools-missing-from-non-admin-agent-tool-gates-ghsa-pj42-fq5j-7r6f](../odysseus-cookbook-read-tools-missing-from-non-admin-agent-tool-gates-ghsa-pj42-fq5j-7r6f/README.md)
- Related record: [odysseus-disabled-mcp-tools-run-by-qualified-name-ghsa-c5c3-83q4-vqqj](../odysseus-disabled-mcp-tools-run-by-qualified-name-ghsa-c5c3-83q4-vqqj/README.md)
- Related record: [odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5](../odysseus-ai-generated-document-title-unescaped-tab-bar-stored-xss-ghsa-fhqp-jwrr-q4p5/README.md)
- Related record: [obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654](../obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654/README.md)
- Related record: [servicenow-bodysnatcher-virtual-agent-api-shared-provider-secret-email-linking-ai-agent-impersonation-cve-2025-12420](../servicenow-bodysnatcher-virtual-agent-api-shared-provider-secret-email-linking-ai-agent-impersonation-cve-2025-12420/README.md)
- Related record: [hermes-agent-messaging-gateway-goal-gate-add-non-admin-host-shell-command-cve-2026-144411](../hermes-agent-messaging-gateway-goal-gate-add-non-admin-host-shell-command-cve-2026-144411/README.md)
- Related record: [github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9](../github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9/README.md)
- Related record: [langroid-chat-user-raw-tool-json-runs-handle-only-tool-without-sender-check-cve-2026-54771](../langroid-chat-user-raw-tool-json-runs-handle-only-tool-without-sender-check-cve-2026-54771/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. The odysseus-dev/odysseus repository advisory GHSA-37jx-7fv2-mfmj (published 2026-12-16, severity Critical, no CVE listed) states that Odysseus did not reserve the internal loopback username internal-tool during registration or account management, so a newly registered or renamed account could assume the internal tool identity and escalate to administrator. That name is the identity the product gives its agent's own tool calls, and its administrator check accepts it without looking at the session user. The case is in scope because the account takes over the identity that authorizes the agent's tool calls; an agent's tool credential is treated as agent tool identity. The sources conflict on versions: the advisory lists 1.0.2 to 1.0.3, including main at 9d0d372, but the maintainers' commit 470712f of June 1, 2026 already reserved the name, and the code at 9d0d372 refuses it. The boundary is routed to Cn-5 (agent tool identity) and Cn-2 (privilege escalation), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.2–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. The administrator check trusted the internal tool name, but account creation and signup did not refuse it, although other code already special-cased that name. [Source](https://github.com/odysseus-dev/odysseus/commit/470712fdcffc3fb61a02496c7488f81b067ea815): Commit message, first and second paragraphs
- **Reach:** Account or added item. The maintainers say a newly registered or renamed account named internal-tool gained administrator rights where registration or username changes were permitted; the attacker must hold an account on the product. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-37jx-7fv2-mfmj): GHSA-37jx-7fv2-mfmj, Summary and Affected configuration; commit 470712f message
- **Impact:** Full control. The advisory states that a newly registered or renamed account could assume the internal tool identity and escalate to administrator privileges. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-37jx-7fv2-mfmj): Summary
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [odysseus-dev/odysseus repository security advisory GHSA-37jx-7fv2-mfmj — Odysseus: privilege escalation via reserved username "internal-tool" (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-37jx-7fv2-mfmj)
- [odysseus-dev/odysseus commit 470712f — Reserve internal sentinel usernames (2026-06-01)](https://github.com/odysseus-dev/odysseus/commit/470712fdcffc3fb61a02496c7488f81b067ea815)
- [odysseus-dev/odysseus core/auth.py at main commit 9d0d372 — create_user and rename_user (2026-10-25)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/core/auth.py#L262-L343)
- [odysseus-dev/odysseus THREAT_MODEL.md at main commit 9d0d372 — Authentication; Internal Tool Loopback (2026-10-25)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/THREAT_MODEL.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
