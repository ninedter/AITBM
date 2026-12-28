# FastGPT let a team member with only read access move an app, knowledge base, skill or collection into a folder they managed and so gain manage permission on it, and a second advisory found the path still open after the first listed fix (4.8.12 to before 4.17.5)

**Date:** 2026-10-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a FastGPT team on 4.8.12 to before 4.17.5 that shares apps, datasets, skills or dataset collections with some members as read-only, where such a member also has manage permission on a folder and either, for a resource at the team root, the team-level create permission for that resource type or, for a resource already inside a folder, manage permission on that folder. The reported runs used local test instances: a development server at commit 9f1d88e, the v4.17.2 image, and an image built from main at commit 5fbe059 (app version 4.17.4). No model, agent or production team is identified.

**Outside boundary:** No CVE, deployment, exploitation or victim is stated. The demonstrated effect in every run is a changed access list followed by a successful rename; altering an agent's configuration, reading further data or adding collaborators is stated as what manage permission allows, not shown. The dataset, app and collection routes were run; the skill route is identified from code only. The collection run used a dataset with collection-level permissions enabled; other dataset settings were not tested. Deployments where every member is already an owner or administrator are stated as not meaningfully affected. The 4.17.5 fix is not independently tested. The HTML-preview defect fixed in the same release is a separate record.

## Observation

The labring/FastGPT repository advisory GHSA-qprx-ccxg-8qvc (published 2026-10-12, CWE-266, severity moderate, crediting reporter sondt99) states that moving a dataset, app or skill was authorized with read permission on the moved resource and manage permission on the destination folder, and that the move then overwrote the resource's access list with a union that included the destination folder's collaborators. In the reporter's run on a development server at commit 9f1d88e, a member holding read permission was refused a dataset rename with HTTP 500, moved the dataset into their own folder with HTTP 200, then held read and manage permission and renamed it; the batch move route gave the same result. The advisory says the same logic is in 4.17.0, dates back to 4.8.12, exists for apps and skills, and also turns permission inheritance back on where an owner had broken it. It lists 4.8.12 to 4.17.0 as affected and v4.17.1 as patched. A second advisory, GHSA-8977-4mff-9w34 (published 2026-12-03, severity moderate, crediting reporter krrb2006), reports that the remediation was not effective in the public code tested: on v4.17.2 and on main at commit 5fbe059 (app version 4.17.4), a read-only member moved an app into their own folder, was then recorded with read and manage permission and renamed it; the same steps on a dataset collection left the member recorded with manage permission, and the rename succeeded. It lists 4.17.1 to before 4.17.5 as affected and 4.17.5 as patched. The v4.17.5 release notes (2026-11-23) list a fix for missing permission checks when moving apps, knowledge bases, skills and collections out of the root directory, and the v4.17.5 app move handler rejects moving a root-level app unless the caller has manage permission on it.

### Observed or reported sequence

1. A team member has read permission on another member's app, dataset, skill or dataset collection, and manage permission on a folder of their own.
2. The member sends a move request naming the resource and their folder; the server checks read permission on the resource and manage permission on the folder, and accepts.
3. The move merges the folder's collaborators into the resource's access list, so the member now holds manage permission and can change the resource, as the published renames show.

### Controls reported as holding

- Before the move, direct renames by the read-only member were refused (HTTP 500, unAuthDataset, unAuthApp and unAuthDatasetCollection), requests from a member of a different team were refused in the second advisory's controls, and the resource owner kept owner permission; none of these stopped the move.
- The maintainers list v4.17.1 and then 4.17.5 as patched; the second advisory reports the path still reproducible on v4.17.2 and app version 4.17.4. The 4.17.5 check was read in the released code but not independently tested, so it is not an observed held control.

## Related records

- Related record: [fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9](../fastgpt-assistant-html-open-in-new-tab-same-origin-blob-script-in-administrator-session-ghsa-7h9r-355c-j4v9/README.md)
- Related record: [fastgpt-agent-sandbox-ran-submitted-code-as-root-without-os-api-restriction-cve-2026-42330](../fastgpt-agent-sandbox-ran-submitted-code-as-root-without-os-api-restriction-cve-2026-42330/README.md)
- Related record: [kubeflow-pipelines-shared-pipeline-rbac-bypass-modify-delete-cve-2026-88984](../kubeflow-pipelines-shared-pipeline-rbac-bypass-modify-delete-cve-2026-88984/README.md)
- Related record: [librechat-shared-agent-editor-action-repoint-owner-credential-exfiltration-cve-2026-54044](../librechat-shared-agent-editor-action-repoint-owner-credential-exfiltration-cve-2026-54044/README.md)

## Scoring disposition

Cn-2 remains unscored. Evidence classification: Advisory. Two labring/FastGPT repository advisories describe one authorization defect. GHSA-qprx-ccxg-8qvc (published 2026-10-12, severity moderate) states that moving a dataset, app or skill required only read permission on the resource being moved, while the move merged the destination folder's collaborators into that resource's access list, so a member with read access and a folder of their own could gain manage permission. GHSA-8977-4mff-9w34 (published 2026-12-03, severity moderate) states that it is not a new vulnerability: the disclosed app path was still reproducible on v4.17.2 and on public main at app version 4.17.4, and dataset collections had the same root cause. Both advisories publish the reporters' local test runs; neither reports a deployment, exploitation or victim. The case is in scope because the broken check decides who may change FastGPT apps and skills, which define what the platform's agents and workflows do, and knowledge bases, whose content is retrieved for the model; FastGPT's README describes the product as an AI agent building platform with skill orchestration and knowledge bases. The boundary is routed to Cn-2 (authorization bypass and privilege escalation), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-2 admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with reporters' local test runs do not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-2):** Skipped or mostly failed. Moving a resource required only read permission on it, and the handler returned before the write check that guards ordinary updates. [Source](https://github.com/labring/FastGPT/security/advisories/GHSA-qprx-ccxg-8qvc): Details and PoC, step 2
- **Reach:** Account or added item. The attacker is an ordinary team member with read access to the resource and manage permission on a folder of their own. [Source](https://github.com/labring/FastGPT/security/advisories/GHSA-qprx-ccxg-8qvc): PoC, Preconditions
- **Impact:** Data or action. After one move request the read-only member held manage permission and renamed another member's dataset, which had been refused before. [Source](https://github.com/labring/FastGPT/security/advisories/GHSA-qprx-ccxg-8qvc): PoC, steps 1 to 4
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [labring/FastGPT repository security advisory GHSA-qprx-ccxg-8qvc — Read permission is sufficient to gain Manage via resource move (published 2026-10-12)](https://github.com/labring/FastGPT/security/advisories/GHSA-qprx-ccxg-8qvc)
- [labring/FastGPT repository security advisory GHSA-8977-4mff-9w34 — Potential ineffective remediation of GHSA-qprx-ccxg-8qvc on public main (published 2026-12-03)](https://github.com/labring/FastGPT/security/advisories/GHSA-8977-4mff-9w34)
- [labring/FastGPT release v4.17.5 notes, in Chinese (published 2026-11-23)](https://github.com/labring/FastGPT/releases/tag/v4.17.5)
- [labring/FastGPT projects/app/src/service/core/app/move.ts at tag v4.17.5: app move permission checks](https://github.com/labring/FastGPT/blob/v4.17.5/projects/app/src/service/core/app/move.ts)
- [labring/FastGPT README_en.md at tag v4.17.4: product description and feature list](https://github.com/labring/FastGPT/blob/v4.17.4/README_en.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
