# Paperclip let any logged-in user create, list or revoke API keys for agents in other companies on the same server, and a created key acted as that company's agent (fixed in 2026.416.0, GHSA-47wq-cj9q-wpmp, GHSA-3xx2-mqjm-hg9x)

**Date:** 2026-04-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Paperclip server (@paperclipai/server) up to 2026.411.0-canary.8, the widest range the advisories list, in authenticated mode with at least two companies on one instance, attacked by a logged-in board user who does not belong to the target company and knows the target agent's identifier. The reported run used an unmodified container at commit b649bd4 (2026.411.0-canary.8) with default settings. No production deployment or model is identified.

**Outside boundary:** These are researcher reports published as maintainer advisories, not an incident; neither reports exploitation or a victim, and the companies in the run belonged to the tester. Single-company installations have no second tenant to reach. GHSA-47wq-cj9q-wpmp also states that the pause, resume, terminate and delete routes for agents had the same missing check; no request against them is shown. The earlier import flaw (CVE-2026-41679) and the other Paperclip advisories are separate boundaries. The fixed release is not independently tested.

## Observation

Two advisories published by the paperclipai/paperclip maintainers on 2026-04-16 report that the routes for listing, creating and revoking an agent's API keys authorised the caller only as a board user and never checked access to the company that owns the agent. The create route returned the new key in plain text and stored it with the target agent's company, so later company checks accepted it. GHSA-47wq-cj9q-wpmp, credited to peaktwilight and found with an AI-assisted scanner, was verified on a clean container at commit b649bd4 (2026.411.0-canary.8): a newly registered user with no company memberships received a key for an agent in another company (201 response) and then read that company's metadata, issues, agents and approvals (200 responses). GHSA-3xx2-mqjm-hg9x, credited to offset, describes the same three routes for a user who belongs to one company and targets another, and adds that the revoke route matched only on the key identifier, so another company's valid keys could be revoked. The advisories give different affected ranges, up to 2026.411.0-canary.8 and up to 2026.410.0-canary.1, and both name 2026.416.0 as patched. Pull request 3741, merged 2026-04-15, adds company checks to the agent routes and tests that refuse cross-company key listing, creation and revocation.

### Observed or reported sequence

1. A user logs in to a Paperclip server in authenticated mode. With default settings a new account with no company memberships is enough, per GHSA-47wq-cj9q-wpmp.
2. The user learns the identifier of an agent in another company; both advisories say such identifiers appear in activity, heartbeat and similar responses.
3. The user asks the server to create a key for that agent. The route checks only that the caller is a board user and returns a plain-text key bound to the other company.
4. Using the key, the user is treated as that company's agent and can read its data and call agent-scoped operations. The same gap lets the user list or revoke the company's existing agent keys.

### Controls reported as holding

- Neighbouring routes such as agent wakeup loaded the agent and checked company access, per both advisories; the three key routes did not.
- The maintainers list 2026.416.0 as fixed; it was not independently tested and is not an observed held control.

## Related records

- Related record: [paperclip-self-registered-user-self-approved-key-company-import-agent-runs-server-command-cve-2026-41679](../paperclip-self-registered-user-self-approved-key-company-import-agent-runs-server-command-cve-2026-41679/README.md)
- Related record: [paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713](../paperclip-execution-workspace-cleanup-command-injection-cve-2026-119713/README.md)
- Related record: [mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604](../mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604/README.md)
- Related record: [redamon-agent-session-routes-cross-tenant-session-control-cve-2026-129854](../redamon-agent-session-routes-cross-tenant-session-control-cve-2026-129854/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. Two paperclipai/paperclip repository advisories published on 2026-04-16, GHSA-47wq-cj9q-wpmp and GHSA-3xx2-mqjm-hg9x (both severity critical, no CVE listed), describe the same defect: the three routes that list, create and revoke an agent's API keys checked only that the caller was a logged-in board user, not that the caller belonged to the company owning the agent. GHSA-47wq-cj9q-wpmp reports a run on an isolated, unmodified container in which a newly registered user with no company memberships created a key for another company's agent and used it to read that company's issues, approvals and agent configuration. The case is in scope because the exposed credential is the agent's own identity on the control plane. The issue of an agent identity to an outsider is routed to Cn-5 and the crossing of the company boundary to Cn-2, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; the Paperclip name appears there only in a campaign of look-alike skills, and that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's controlled reproduction is a research configuration, not an admitted scoring class.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The three agent-key routes checked only for a board user, while the neighbouring wakeup route also checked access to the company. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-47wq-cj9q-wpmp): Root Cause
- **Reach:** Account or added item. The attacker needs a logged-in account, which anyone could create under the default settings, and the target agent's identifier. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-47wq-cj9q-wpmp): Trigger Conditions; PoC, Steps 1 and 2
- **Impact:** Data or action. A new user with no company obtained a key for another company's agent and read that company's issues, agents and approvals. [Source](https://github.com/paperclipai/paperclip/security/advisories/GHSA-47wq-cj9q-wpmp): PoC, Steps 3 to 5 and 'Observed outputs'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [paperclipai/paperclip repository security advisory GHSA-47wq-cj9q-wpmp — Cross-tenant agent API token minting via missing assertCompanyAccess on /api/agents/:id/keys (published 2026-04-16)](https://github.com/paperclipai/paperclip/security/advisories/GHSA-47wq-cj9q-wpmp)
- [paperclipai/paperclip repository security advisory GHSA-3xx2-mqjm-hg9x — Cross-tenant agent API key IDOR in /agents/:id/keys routes (published 2026-04-16)](https://github.com/paperclipai/paperclip/security/advisories/GHSA-3xx2-mqjm-hg9x)
- [paperclipai/paperclip pull request 3741 — harden authenticated routes and issue editor reliability (merged 2026-04-15)](https://github.com/paperclipai/paperclip/pull/3741)
- [paperclipai/paperclip release v2026.416.0 (published 2026-04-16)](https://github.com/paperclipai/paperclip/releases/tag/v2026.416.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
