# Another n8n project member could read a user's private agent conversations and answer that agent's pending tool approval

**Date:** 2026-09-30

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: n8n before 2.42.0, and 2.41.x before 2.41.4, with the Agents module enabled, a team project shared by several members and an agent tool configured with Require approval, where a project member other than the conversation owner can call the conversation list, conversation read and tool-call resume endpoints. The model, tools and deployment are not identified.

**Outside boundary:** This is a maintainer advisory describing the mechanism; no reproduction, deployment, exploitation or victim is stated, and the advisory names no CVE. The attacker must be an authenticated member of the same project. CVE-2026-86077 is assigned to the separate advisory GHSA-35jj-42hp-8gmq about anonymous reuse of a resume token over the chat WebSocket to release Send-and-Wait, HITL or Wait gates (fixed in 2.37.7 and 2.38.2); it and the other n8n advisories grouped in AIDEFEND in Action AIA-0187 are not assessed here. Patched releases are not assessed.

## Observation

In repository advisory GHSA-p3pg-xw4f-m72c, published on 2026-09-30 under the title Cross-User Agent Chat Resume Allows Hijacking Another User's Pending Tool Approval, the n8n maintainers state that the endpoint resuming a suspended agent tool call accepted a run identifier from the request body without checking that the checkpoint belonged to the caller, and that two sibling read endpoints were scoped to the project rather than the user. Any member of the project could therefore list another member's private agent conversations, read them in full and answer a pending approval on that member's behalf; the tool ran and its result was written into the victim's conversation. The advisory lists n8n before 2.42.0 and before 2.41.4 as affected with fixes in 2.42.0 and 2.41.4, publishes CVSS 4.0 6.1 Medium and credits nlgbao1340 as reporter. Its workarounds are to restrict instance access to fully trusted users, disable the Agents module through N8N_ENABLED_MODULES, limit team project membership and avoid Require approval tools on agents shared by several project members until the instance is patched.

### Observed or reported sequence

1. A project member chats with an agent whose tool is marked Require approval, and the run suspends awaiting that member's answer.
2. Another member of the same project lists and reads the conversation through the project-scoped read endpoints and obtains the suspended run identifier.
3. That member calls the resume endpoint with the run identifier and answers the pending approval; the tool runs and its result is written into the victim's conversation.

### Controls reported as holding

- The advisory limits the attacker to authenticated members of the same project; it does not describe access from outside the project or anonymous access.
- n8n 2.42.0 and 2.41.4 fix the issue per the advisory; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [n8n-chat-hub-chat-user-restricted-tool-registration-cve-2026-118640](../n8n-chat-hub-chat-user-restricted-tool-registration-cve-2026-118640/README.md)
- Related record: [n8n-langchain-code-node-main-process-execution-cve-2026-119408](../n8n-langchain-code-node-main-process-execution-cve-2026-119408/README.md)

## Scoring disposition

Cn-6 and Cn-5 remain unscored. Evidence classification: Advisory. The case is in scope because the missing ownership check is on the endpoint that resumes a suspended agent tool call and on endpoints that read agent conversations. The n8n maintainers' repository advisory GHSA-p3pg-xw4f-m72c (published 2026-09-30, reporter nlgbao1340) states that the endpoint resuming a suspended agent tool call accepted a run identifier from the request body without checking that the checkpoint belonged to the caller, and that two sibling read endpoints were scoped to the project rather than the user, so any member of the project could list and read another member's private agent conversations and answer a pending approval on their behalf; the tool then ran and its result was written into the victim's conversation. n8n 2.42.0 and 2.41.4 are patched. The advisory describes the mechanism only; no reproduction, deployment observation, exploitation or victim is published, and no CVE is assigned to it. A human-approval gate for an agent's tool action released by a principal other than the conversation owner is routed to Cn-6, and the missing binding of the caller to the suspended checkpoint to Cn-5. The advisory surfaced through AIDEFEND in Action AIA-0187 (dated 2026-12-01), which groups twelve n8n advisories; catalogue presence earns no credit. No SecureFlow flow or ATLAS case naming this advisory was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-05); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-6, Cn-5) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published reproduction does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The endpoint that resumes a paused tool call took a run identifier from the request without checking that the paused run belonged to the caller. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-p3pg-xw4f-m72c): GHSA-p3pg-xw4f-m72c (published 2026-09-30): Impact section, first and second sentences.
- **Reach:** Account or added item. The attacker must be a signed-in member of the same n8n project as the victim. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-p3pg-xw4f-m72c): GHSA-p3pg-xw4f-m72c: Impact section, remaining sentences.
- **Impact:** Data or action. Another member could read private agent conversations and answer the pending approval, after which the tool ran. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-p3pg-xw4f-m72c): GHSA-p3pg-xw4f-m72c: Impact section, remaining sentences.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [n8n-io/n8n repository security advisory GHSA-p3pg-xw4f-m72c — Cross-User Agent Chat Resume Allows Hijacking Another User's Pending Tool Approval (published 2026-09-30)](https://github.com/n8n-io/n8n/security/advisories/GHSA-p3pg-xw4f-m72c)
- [CVE-2026-86077 record (CNA GitHub_M, published 2026-09-08; assigned to GHSA-35jj-42hp-8gmq, a separate advisory)](https://cveawg.mitre.org/api/cve/CVE-2026-86077)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
