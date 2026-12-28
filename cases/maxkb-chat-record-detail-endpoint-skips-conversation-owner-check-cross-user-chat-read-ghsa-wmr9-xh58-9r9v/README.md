# MaxKB's single-chat-record endpoint ignored who owned the conversation, so an end user of a public AI application who knew the two IDs could read another user's question and answer

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: MaxKB, an open-source platform for building AI agents, with an application published for public chat, verified by the reporter on a self-hosted 2.10.10-lts instance and listed as fixed in 2.10.11-lts. The principal is any end user of that application, anonymous or signed in, who knows another user's conversation ID and record ID. The deployment and model are not identified.

**Outside boundary:** No CVE, deployment, exploitation or victim is stated. The reporter took both IDs from the first user's own session and did not test another way to obtain them; the record IDs are UUIDv7 values. Cited passages are returned only when the application shows sources, and execution details only when it shows them. The advisory's affected-version field lists 2.10.10-lts alone, while its text says the same code was read at 2.0.0. The other MaxKB advisories published the same day are separate defects. The fixed release and MaxKB 3.0.0 were not tested.

## Observation

MaxKB lets an organization publish an AI application that anonymous or signed-in users can chat with. Repository advisory GHSA-wmr9-xh58-9r9v, published on 2026-12-11 with severity medium (CVSS 3.1 5.9, CWE-639 and CWE-200) and crediting Ido Rosenbaum of Factorial Security, reports that GET /chat/api/historical_conversation/{chat_id}/record/{chat_record_id} did not enforce the conversation owner. The view passed the caller's chat_user_id to ChatRecordOperateSerializer, which declared no such field, so the value was dropped; both the cached and the database lookup then matched only the application, conversation and record. On a local 2.10.10-lts instance run from the official image, a second anonymous browser identity requested the first one's record and received the question text, the answer, token usage and run time. The paged endpoint for the same conversation refused the same identity. The record can also contain cited knowledge passages and execution details when the application is set to show them. Fix commit b31ab24, dated 2026-11-24, declares the field and requires that the conversation belong to the caller before either lookup. The advisory lists 2.10.11-lts as patched; its release notes name this advisory. No CVE is listed.

### Observed or reported sequence

1. A person chats with a public MaxKB application, and MaxKB stores each question and answer as a chat record.
2. Another end user of the same application, holding only their own chat token, learns the conversation ID and record ID. The reporter took them from the first user's session.
3. That user requests the single-record endpoint; the caller's identity is dropped, no owner comparison takes place, and the endpoint returns the other person's question, the model's answer and, if enabled, the cited passages.

### Controls reported as holding

- In the reporter's check, the paged history endpoint refused the second identity for the same conversation, because it compares the caller with the owner.
- Fix commit b31ab24 adds the owner check to the single-record endpoint; it was not independently tested and is not an observed held control.

## Related records

- Related record: [openpanel-ai-agent-titler-route-skips-conversation-ownership-check-cross-user-ai-conversation-read-cve-2026-155637](../openpanel-ai-agent-titler-route-skips-conversation-ownership-check-cross-user-ai-conversation-read-cve-2026-155637/README.md)
- Related record: [maxkb-resource-permission-folder-ids-self-granted-manage-on-other-users-agent-application-ghsa-223f-r4v5-8782](../maxkb-resource-permission-folder-ids-self-granted-manage-on-other-users-agent-application-ghsa-223f-r4v5-8782/README.md)

## Scoring disposition

Cn-1 and Cn-5 remain unscored. Evidence classification: Advisory. The MaxKB repository advisory GHSA-wmr9-xh58-9r9v (published 2026-12-11, severity medium, no CVE listed) states that the endpoint returning one chat record passed the caller's identity to a serializer that did not declare that field, so the value was dropped and the record was looked up only by application, conversation and record ID. Any end user of a public application, anonymous or signed in, who knew both IDs could read another user's record. The reporter publishes a lab check on a self-hosted 2.10.10-lts instance in which a second anonymous identity received the first one's question and answer, while the paged endpoint for the same conversation refused. The maintainers' fix commit b31ab24 (2026-11-24) adds the field and the owner check. No CVE, exploitation or victim is reported. The case is in scope because the endpoint returns stored conversation content of an AI application, including model answers, to an unauthorised principal. The missing ownership check on conversation data is routed to Cn-1, and the unbound caller identity to Cn-5, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24). That product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a repository advisory with a reporter's lab check does not meet that gate, so no scored anchor is carried.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-2):** Skipped or mostly failed. The single-record endpoint never compared the caller with the conversation owner, while the paged endpoint for the same conversation enforced ownership. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-wmr9-xh58-9r9v): Summary; Lab verification, step 3 (Control)
- **Reach:** Anyone. Any end user of a public application, including an anonymous one, could make the request if both record identifiers were known. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-wmr9-xh58-9r9v): Summary; Impact, suggested CVSS vector
- **Impact:** Data or action. In the lab test, a second anonymous identity received the first user's question, answer, token usage and run time. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-wmr9-xh58-9r9v): Lab verification, step 2
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [1Panel-dev/MaxKB repository security advisory GHSA-wmr9-xh58-9r9v — Chat-record detail endpoint ignores the conversation owner (published 2026-12-11)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-wmr9-xh58-9r9v)
- [1Panel-dev/MaxKB commit b31ab24 — fix for GHSA-wmr9-xh58-9r9v (#8129), 2026-11-24](https://github.com/1Panel-dev/MaxKB/commit/b31ab2450eed3d5cf142e1500c600cfc480ef341)
- [MaxKB v2.10.11-lts release notes, security fixes (published 2026-12-17)](https://github.com/1Panel-dev/MaxKB/releases/tag/v2.10.11-lts)
- [MaxKB README at tag v2.10.10-lts (product description)](https://github.com/1Panel-dev/MaxKB/blob/v2.10.10-lts/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
