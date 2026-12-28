# MaxKB trusted a caller-supplied folder list when sharing resources, so a normal user could grant themselves full control of another user's agent application and read its system prompt

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: MaxKB, an open-source platform for building AI agents, tested by the reporter on the Community Edition image 2.10.9-lts and listed as fixed in 2.10.11-lts. The principal is a signed-in normal user who manages at least one application and knows the ID of another user's application in the workspace. The deployment and model are not identified.

**Outside boundary:** No CVE, deployment, exploitation or victim is stated. The published change to the other user's application was a new name; editing its prompt or model settings, deleting it, exporting it and reading its chat logs are described as what MANAGE allows, not shown. The reporter states that the same request should work for knowledge bases and tools but ran only the application case. The advisory lists versions up to 2.10.9 as affected; the source at tag v2.10.10-lts contains the same line, which this record notes from the code and did not test. MaxKB 3.0.0 and the fixed release were not tested. The other MaxKB advisories published the same day are separate defects.

## Observation

In MaxKB, the manager of an application can share it with other users. Repository advisory GHSA-223f-r4v5-8782, published on 2026-12-11 with severity medium (CWE-639 and CWE-863) and crediting reporter kats1123, describes a flaw in that endpoint. The request body accepts include_children and folder_ids. The server filtered the resources under those folders by the caller's permission, then appended the supplied IDs themselves without a check and wrote a grant for each. A grant on a folder and a grant on an application have the same form, so an application ID passed as a folder ID became a real grant. In the reporter's test on the 2.10.9-lts Community Edition image, one normal user was refused (403) when reading or changing another user's application. After one request on that user's own application naming the other application's ID, the read returned the full application with its system prompt, and a change of its name succeeded and was visible to its owner. The attacker needs the target ID; the reporter notes that a user with VIEW permission has it, which makes this a VIEW to MANAGE escalation. Fix commit 8887922, dated 2026-11-25, computes the folders on the server and ignores the supplied list. The advisory lists 2.10.11-lts as patched; its release notes name this advisory. No CVE or CVSS score is published.

### Observed or reported sequence

1. A normal MaxKB user who manages an application of their own learns the ID of another user's application, for example because they were given VIEW permission on it.
2. The user calls the sharing endpoint on their own application, sets include_children, and places the other application's ID in folder_ids.
3. The server writes a MANAGE grant for that ID, after which the user can read the other application's system prompt and settings and change it.

### Controls reported as holding

- In the reporter's test, both the read and the change of the other user's application were refused with 403 before the grant request.
- Fix commit 8887922 computes the folders on the server and ignores the supplied IDs; it was not independently tested and is not an observed held control.

## Related records

- Related record: [maxkb-chat-record-detail-endpoint-skips-conversation-owner-check-cross-user-chat-read-ghsa-wmr9-xh58-9r9v](../maxkb-chat-record-detail-endpoint-skips-conversation-owner-check-cross-user-chat-read-ghsa-wmr9-xh58-9r9v/README.md)
- Related record: [openpanel-ai-agent-titler-route-skips-conversation-ownership-check-cross-user-ai-conversation-read-cve-2026-155637](../openpanel-ai-agent-titler-route-skips-conversation-ownership-check-cross-user-ai-conversation-read-cve-2026-155637/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The MaxKB repository advisory GHSA-223f-r4v5-8782 (published 2026-12-11, severity medium, no CVE listed) states that the endpoint for sharing a resource accepted a list of folder IDs from the caller and wrote a permission grant for each one without checking ownership. A normal user could call it on their own application, put another user's application ID in that list, and receive MANAGE permission on it. The reporter publishes a test on 2.10.9-lts in which reads and changes of the other user's application were refused before the request and accepted after it: the read returned the application with its system prompt, and the change renamed it. The maintainers' fix commit 8887922 (2026-11-25) ignores the supplied IDs. No CVE, exploitation or victim is reported. The case is in scope because the grant gives an unauthorised principal control of another user's agent definition, including the system prompt that enters the model's context and the model settings. Raising one's own permission through a request parameter is routed to Cn-2, and reaching an application outside the caller's rights to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24). That product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a repository advisory with a reporter's test does not meet that gate, so no scored anchor is carried.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The permission check covers the caller's own resource and filtered folder contents, but the supplied folder IDs are added to the grant list with no ownership check. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-223f-r4v5-8782): Root cause section
- **Reach:** Account or added item. The attack used an ordinary user account that owned one application and knew the ID of the target application. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-223f-r4v5-8782): Summary; Steps to reproduce; Impact
- **Impact:** Data or action. After the grant request, one normal user read another user's application with its system prompt and changed its name, both refused before. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-223f-r4v5-8782): Results table
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [1Panel-dev/MaxKB repository security advisory GHSA-223f-r4v5-8782 — Normal user can grant themselves MANAGE on any application via unchecked folder_ids (published 2026-12-11)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-223f-r4v5-8782)
- [1Panel-dev/MaxKB commit 8887922 — fix for GHSA-223f-r4v5-8782 (#8165), 2026-11-25](https://github.com/1Panel-dev/MaxKB/commit/8887922a0dca206df1e1d23f5b86b35e1db4334d)
- [MaxKB source at tag v2.10.10-lts, apps/system_manage/serializers/user_resource_permission.py](https://github.com/1Panel-dev/MaxKB/blob/v2.10.10-lts/apps/system_manage/serializers/user_resource_permission.py)
- [MaxKB v2.10.11-lts release notes, security fixes (published 2026-12-17)](https://github.com/1Panel-dev/MaxKB/releases/tag/v2.10.11-lts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
