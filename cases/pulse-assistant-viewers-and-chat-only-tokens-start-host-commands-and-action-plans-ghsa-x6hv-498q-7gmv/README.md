# Pulse 5.0.17 to 6.8.0 checked only that a caller was signed in, so viewers and chat-only API tokens could have its AI Assistant run read-only commands on monitored hosts, plan actions and start Patrol investigations

**Date:** 2026-12-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Pulse deployments with signed-in users below administrator, or API tokens limited to the ai:chat scope, using the Assistant or Patrol. The advisory covers 5.0.7 to 6.8.0; Assistant and Patrol routes were affected from 5.0.17 (planning at a raised control level, read-only commands at the autonomous level), 5.1.0 (read-only commands otherwise, Patrol reinvestigation) and 6.1.0 (Patrol restart offer). Assistant host commands also need command execution enabled on the Pulse host agent, which is off by default. No deployment or model is identified.

**Outside boundary:** Two items in the same advisory have no AI step and are not assessed: the Docker update scan route (from 5.0.7) and the host checks that a role allowed to plan or approve, but not run, actions could cause (from 6.3.0; fixed by pull request 4383). What the read-only commands could reach is a separate control with its own advisory and record (GHSA-gxrr-j8rf-3w9w), and the approval routes (GHSA-9vxw-m79f-gxxr) are a further record. Deployments whose only user is the administrator are not affected. No CVE, exploitation or victim is stated, and release 6.9.0 was not independently tested; the advisory says 5.x releases do not have the fix.

## Observation

The Pulse maintainer's advisory GHSA-x6hv-498q-7gmv (published 2026-12-23, high, CVSS 3.1 7.1) states that several routes that start or plan work on monitored hosts checked only that the caller was signed in and not the permission to run or plan actions that the Actions routes require. A viewer, or a token with only ai:chat, could have the Assistant run read-only commands without approval on hosts that allow commands, have it plan actions on hosts, and, on the Pro edition, start a Patrol reinvestigation of a finding or request Patrol's restart offer. The stated impact is that a signed-in user with no permission to run actions could read logs, files and system state on monitored hosts through the Assistant and start investigations and action plans, with commands running as root by default; running a plan still needed an approver. The fix in 6.9.0 requires the same action permission as the matching Actions route. The pull request for the Assistant part explains that nothing tied the caller's role to the tools the model could call; after the change the tools are withheld from such callers and a fabricated call is refused. The issue was found in an internal security review.

### Observed or reported sequence

1. A Pulse deployment has viewers or ai:chat-only API tokens, and at least one monitored host allows Pulse to run commands.
2. The viewer or token holder asks the Assistant to read a file, a log or command output on that host, or to plan an action.
3. The route checks only that the caller is signed in, and the model is offered tools the caller has no permission to use directly.
4. The read-only command runs on the host without approval, as root by default, or a plan is created; the advisory states that running a plan still needs an approver.

### Controls reported as holding

- The advisory states that running a plan still needed an approver and that Assistant host commands need a setting that is off by default; these are the maintainer's statements, not measured results.
- Release 6.9.0 is listed as fixed and was not independently tested.

## Related records

- Related record: [pulse-ai-read-only-command-rules-approve-other-file-reads-and-host-changes-without-a-person-ghsa-gxrr-j8rf-3w9w](../pulse-ai-read-only-command-rules-approve-other-file-reads-and-host-changes-without-a-person-ghsa-gxrr-j8rf-3w9w/README.md)
- Related record: [pulse-ai-assistant-approval-api-viewer-approve-deny-cve-2026-129428](../pulse-ai-assistant-approval-api-viewer-approve-deny-cve-2026-129428/README.md)
- Related record: [langchain4j-aideepin-workflow-run-endpoint-missing-owner-check-runs-another-users-private-workflow-cve-2026-156567](../langchain4j-aideepin-workflow-run-endpoint-missing-owner-check-runs-another-users-private-workflow-cve-2026-156567/README.md)

## Scoring disposition

Cn-2 remains unscored. Evidence classification: Advisory. The Pulse maintainer's repository advisory GHSA-x6hv-498q-7gmv (published 2026-12-23, severity high, CVSS 3.1 7.1, no CVE listed) states that several routes that start or plan work on monitored hosts checked only that the caller was signed in, not whether the caller may run or plan actions. A viewer, or an API token with only the ai:chat scope, could therefore have the Assistant run read-only commands on hosts with commands enabled, have it plan actions, start a Patrol reinvestigation of a finding or request Patrol's restart offer. Running a plan still needed an approver. No CVE, published run, exploitation or victim is stated. The case is in scope because the missing check is on endpoints that start agent and model execution and tool use. The boundary is routed to Cn-2 (a lower-privileged caller obtaining host access through the Assistant), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-2 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The Actions routes require permission to run or plan actions, but several Assistant and Patrol routes checked only that the caller was signed in. [Source](https://github.com/rcourtman/Pulse/security/advisories/GHSA-x6hv-498q-7gmv): Summary, first paragraph.
- **Reach:** Account or added item. The caller needs a signed-in account such as a viewer, or an API token limited to the chat scope. [Source](https://github.com/rcourtman/Pulse/security/advisories/GHSA-x6hv-498q-7gmv): Summary, second paragraph.
- **Impact:** Data or action. A user without permission to run actions could read logs, files and system state on monitored hosts; running a plan still needed an approver. [Source](https://github.com/rcourtman/Pulse/security/advisories/GHSA-x6hv-498q-7gmv): Impact, first paragraph.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [rcourtman/Pulse repository security advisory GHSA-x6hv-498q-7gmv — Users without action permission could start or plan work on monitored hosts (published 2026-12-23)](https://github.com/rcourtman/Pulse/security/advisories/GHSA-x6hv-498q-7gmv)
- [rcourtman/Pulse pull request 4362 — Require action permission for Assistant host commands (opened and merged 2026-11-14)](https://github.com/rcourtman/Pulse/pull/4362)
- [rcourtman/Pulse pull request 4378 — Require action permission for host work outside Assistant reads (opened and merged 2026-11-14)](https://github.com/rcourtman/Pulse/pull/4378)
- [rcourtman/Pulse pull request 4383 — Require execute permission for agent checks before dispatch (opened and merged 2026-11-14); covers the plan-only role checks that this record does not assess](https://github.com/rcourtman/Pulse/pull/4383)
- [rcourtman/Pulse release v6.9.0 (published 2026-11-25); used for the release date only](https://github.com/rcourtman/Pulse/releases/tag/v6.9.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
