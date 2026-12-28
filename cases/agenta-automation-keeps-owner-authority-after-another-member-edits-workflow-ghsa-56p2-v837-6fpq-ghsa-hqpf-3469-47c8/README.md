# Agenta kept running an automation with its owner's authority after another member had changed the workflow, so a member who could edit it could run code as the owner or collect the owner's token

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Agenta (pip package agenta) with automations (schedules, event triggers and wake-ups) that run workflows which members other than the automation's owner can edit. The version ranges differ: 0.105.0 to 0.133.4 for code run with the owner's rights, and up to 0.133.1 for the token sent to the workflow URL. No deployment, agent, model or user role is identified.

**Outside boundary:** These are maintainer advisories without a proof of concept or run output; no CVE, exploitation or victim is stated. The default local code runner, on which member-written code can read the services container's environment, is treated by Agenta as running trusted code, according to the first advisory, and is not assessed here as a sandbox. Other Agenta advisories are separate. Versions 0.133.2 and 0.133.5 are not independently tested.

## Observation

Advisory GHSA-56p2-v837-6fpq (published 2026-12-17, severity medium, CWE-269) states that an Agenta automation, meaning a schedule, an event trigger or a wake-up, runs its workflow with the rights of its owner, and that the next run still used those rights after another member had changed the workflow. A member who could edit the workflow could therefore run their own code with the owner's rights. The advisory adds that with the default local runner such code runs inside the services container, whose environment in 0.133.4 and earlier includes the admin key AGENTA_AUTH_KEY. Affected versions are 0.105.0 to 0.133.4; from 0.133.5 an automation pauses when someone other than its owner made the last change, until the owner has checked it. Advisory GHSA-hqpf-3469-47c8 (published the same day, severity high, CWE-269 and CWE-522) covers a second path up to 0.133.1: for each scheduled run Agenta signed a token for the user who created the schedule and sent it to the URL set in the workflow revision, which any workflow editor could change. The token had no audience and the API accepted it on every route, so a member could receive it on their own server and act as that user for 15 minutes on every scheduled run. The advisory's example is a member who transfers the organization to themselves when the creator is an Owner. Version 0.133.2 is listed as patched. Both advisories credit the same reporter.

### Observed or reported sequence

1. A user with more rights creates an automation, for example a schedule, for a workflow that other project members can edit.
2. A member with edit rights changes the workflow: either its code (0.105.0 to 0.133.4), or the URL that the scheduled run calls (up to 0.133.1).
3. At the next run Agenta still acts for the owner. The member's code runs with the owner's rights, or the member's server receives the owner's token and can use it for 15 minutes, as the advisories describe.

### Controls reported as holding

- None observed. The token's 15-minute lifetime limits each captured token, but the second advisory notes that every scheduled run supplies a new one.
- The pause introduced in 0.133.5, the 0.133.2 patch and the workarounds (pausing such automations, restricting edit rights, reviewing external URLs) were not independently tested and are not observed held controls.

## Related records

- Related record: [agenta-mcp-gateway-path-substring-invite-check-cross-organization-mcp-tool-connections-ghsa-mrv3-5c39-74c9](../agenta-mcp-gateway-path-substring-invite-check-cross-organization-mcp-tool-connections-ghsa-mrv3-5c39-74c9/README.md)
- Related record: [agenta-llm-v0-built-in-file-tools-read-services-host-files-ghsa-fp4p-884r-2wqp](../agenta-llm-v0-built-in-file-tools-read-services-host-files-ghsa-fp4p-884r-2wqp/README.md)
- Related record: [agenta-span-query-content-filter-sql-injection-cross-tenant-llm-agent-traces-cve-2026-142652](../agenta-span-query-content-filter-sql-injection-cross-tenant-llm-agent-traces-cve-2026-142652/README.md)
- Related record: [gitlab-duo-automations-service-account-sessions-beyond-intended-scope-cve-2026-139868](../gitlab-duo-automations-service-account-sessions-beyond-intended-scope-cve-2026-139868/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. Two repository advisories that the Agenta maintainers published on 2026-12-17, both credited to one reporter, describe how an automation kept its owner's authority after another project member had changed the workflow it runs. GHSA-56p2-v837-6fpq (Agenta 0.105.0 up to and including 0.133.4, patched in 0.133.5) states that a member who could edit the workflow could run their own code with the owner's rights on the next run. GHSA-hqpf-3469-47c8 (up to and including 0.133.1, patched in 0.133.2) states that each scheduled run sent a token signed for the schedule's creator to the workflow's URL, which any workflow editor could change, so the editor could collect the token and act as that user until it expired after 15 minutes. Agenta's documentation defines an automation as the agent a user already works with, started by a schedule or an event. No reproduction output, exploitation, deployment or victim is published, and neither advisory lists a CVE. The case is in scope because the missing check decides whose authority an unattended agent or workflow run carries after an unauthorised change. The run identity that was not bound to the version its owner had approved is routed to Cn-5, and the resulting privilege escalation to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-5 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories without a published reproduction do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. After another member changed the workflow the next run still used the owner's rights, although saving the automation itself makes it run with the saving member's rights. [Source](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-56p2-v837-6fpq): Summary, first paragraph; After the upgrade
- **Reach:** Account or added item. The attacker must be a member of the project who is able to edit the workflow that the automation runs. [Source](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-56p2-v837-6fpq): Summary, first paragraph
- **Impact:** Full control. The maintainers state that such a member could run their own code with the rights of the automation's owner. [Source](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-56p2-v837-6fpq): Summary, first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Agenta-AI/agenta repository security advisory GHSA-56p2-v837-6fpq — A member who edits a scheduled workflow can run code with the schedule owner's rights (published 2026-12-17)](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-56p2-v837-6fpq)
- [Agenta-AI/agenta repository security advisory GHSA-hqpf-3469-47c8 — Workspace member can capture another user's Secret token through a scheduled workflow URL (published 2026-12-17)](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-hqpf-3469-47c8)
- [Agenta-AI/agenta release v0.133.5 (2026-12-17)](https://github.com/Agenta-AI/agenta/releases/tag/v0.133.5)
- [Agenta-AI/agenta release v0.133.2 (2026-12-06)](https://github.com/Agenta-AI/agenta/releases/tag/v0.133.2)
- [Agenta documentation: Automations, at tag v0.133.1](https://github.com/Agenta-AI/agenta/blob/v0.133.1/docs/docs/concepts/07-automations.mdx)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
