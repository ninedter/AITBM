# MaxKB checked permission only for the knowledge base named in the web address, not for the document ids in the request, so an ordinary user could export, change or delete other users' knowledge-base documents (up to 2.10.10-lts)

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted, multi-user MaxKB server on which an ordinary USER who owns one knowledge base sends requests under that knowledge base's address with document or paragraph ids belonging to another user's knowledge base. The batch and export handlers are affected up to 2.10.10-lts, batch question generation up to 2.10.8-lts, and the single-object routes from 2.0.0 to 2.10.2-lts. The runs used one default workspace or one shared workspace; no deployment, organisation or model is identified.

**Outside boundary:** Every path needs the target's UUIDv7 id. One advisory notes that ids appear in chat answers' source references when source display is on, and two use a read-only share as the source of ids; no run obtains an id from a stranger's knowledge base. Changed answers from an agent after a document was altered or deleted are not shown. GHSA-8vq2-738c-w75h states that other workspaces are affected too, while the reporter of GHSA-cxff-h4r6-fqgj asks the maintainers whether that is so; no cross-workspace run is published. The effect of the batch cancel call is unverified. The export-archive file read in GHSA-8vq2-738c-w75h is a related gap in a different check (file authorization) and is kept here because the advisory reports it with the export handlers. Two other September 2026 advisories, on moving documents into another user's knowledge base (GHSA-4rc6-vvgg-w8gc) and on linking questions to another user's paragraphs (GHSA-8562-p4hq-mxx5), are not assessed here. The fixes were read in source but not independently tested.

## Observation

MaxKB's permission check for knowledge-base requests looked at the knowledge base in the address. Several handlers then acted on document or paragraph ids sent with the request without checking that they belonged to it. The first advisory, GHSA-58cm-c5jq-96vf of September 2, 2026 (CVE-2026-77517), showed a user reading and overwriting a paragraph in another user's knowledge base. GHSA-9278-wqrm-vfcg of November 19, 2026 showed the same gap in batch question generation: the other user's paragraph text was sent to the configured model endpoint and generated questions were added to that user's knowledge base. Two advisories of December 11, 2026 covered the remaining batch and export handlers. In GHSA-cxff-h4r6-fqgj, reported by Ido Rosenbaum of Factorial Security, a user with no access to a knowledge base exported a document's full text from it, deleted the document, removed a paragraph and switched a document to direct return on a matching search. In GHSA-8vq2-738c-w75h a user with a read-only share deleted a document they were refused permission to delete, and an export archive included another user's stored file. The document and paragraph requests were refused with 403 when they named the victim's knowledge base, and the stored file was refused with 403 at its own address. The maintainers list v2.10.9-lts as fixed for question generation and v2.10.11-lts for the batch and export handlers; the September advisory lists no patched version, and the single-object checks were changed in a commit of July 2026. No exploitation or victim is reported.

### Observed or reported sequence

1. A MaxKB user creates a knowledge base of their own, which gives them full permission on it.
2. The user obtains a document or paragraph id from another user's knowledge base, for example from the source references in a chat answer or through a read-only share.
3. The user sends a batch, export or question-generation request under their own knowledge base's address with the other user's ids in the body; the permission check passes and the handler exports, changes, deletes or sends to a model the other user's content.

### Controls reported as holding

- Requests beyond the user's grants that named the victim's knowledge base in the address were refused with 403 in every published run; naming the attacker's own knowledge base avoided that check.
- Sibling handlers that did bind the ids refused the same request: paragraph creation in the run published in September 2026, and batch question generation on 2.10.10-lts after its fix. The later fixes in v2.10.11-lts were not independently tested, so they are not an observed held control.

## Related records

- Related record: [maxkb-unscoped-model-loader-lets-users-run-models-they-have-no-permission-for-ghsa-vr63-v4qr-v7r4](../maxkb-unscoped-model-loader-lets-users-run-models-they-have-no-permission-for-ghsa-vr63-v4qr-v7r4/README.md)
- Related record: [maxkb-document-extraction-workflow-node-anonymous-chat-visitor-reads-protected-knowledge-base-file-ghsa-wmwc-4v38-3ccv](../maxkb-document-extraction-workflow-node-anonymous-chat-visitor-reads-protected-knowledge-base-file-ghsa-wmwc-4v38-3ccv/README.md)
- Related record: [ragflow-document-read-endpoints-cross-tenant-knowledge-base-file-access-cve-2026-156860](../ragflow-document-read-endpoints-cross-tenant-knowledge-base-file-access-cve-2026-156860/README.md)
- Related record: [db-gpt-knowledge-api-unauthenticated-cross-user-rag-knowledge-space-deletion-cve-2026-145864](../db-gpt-knowledge-api-unauthenticated-cross-user-rag-knowledge-space-deletion-cve-2026-145864/README.md)
- Related record: [open-webui-retrieval-layer-serves-other-users-private-knowledge-bases-without-access-check-cve-2026-45398](../open-webui-retrieval-layer-serves-other-users-private-knowledge-bases-without-access-check-cve-2026-45398/README.md)
- Related record: [emcp-tools-wordpress-mcp-content-tools-check-general-editing-right-not-target-post-type-or-taxonomy-ghsa-8rqg-r23v-w75j](../emcp-tools-wordpress-mcp-content-tools-check-general-editing-right-not-target-post-type-or-taxonomy-ghsa-8rqg-r23v-w75j/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. Four MaxKB repository advisories describe one missing binding: the permission check covered the knowledge base in the request address, and the handler then acted on document or paragraph ids from the request without checking that they belong to that knowledge base. An ordinary USER could name their own knowledge base and another user's object ids. They differ in the handlers and versions. GHSA-58cm-c5jq-96vf (CVE-2026-77517, published 2026-09-02) covers reading and changing single documents and paragraphs in 2.0.0 to 2.10.2-lts; GHSA-9278-wqrm-vfcg (published 2026-11-19) covers batch question generation up to 2.10.8-lts, which sent the other user's document text to the configured model endpoint, a stub in the test; GHSA-cxff-h4r6-fqgj and GHSA-8vq2-738c-w75h (both published 2026-12-11) cover the remaining batch and export handlers, tested on 2.10.10-lts and fixed in v2.10.11-lts. Each advisory publishes a reporter's local run in which the same request was refused with 403 when it named the victim's knowledge base. All four are rated medium. No deployment, exploitation or victim is reported. The case is in scope because the affected objects are the documents, paragraphs, retrieval settings and embeddings that MaxKB's agents retrieve from. Access to knowledge outside the caller's grants is routed to Cn-1 (scope enforcement), and a read-only collaborator gaining the power to delete to Cn-2 (escalation prevention), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with reporters' local runs and a CVE record do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-2):** Skipped or mostly failed. The permission check covered only the knowledge base in the URL; batch handlers never checked that the document ids in the body belonged to it, although sibling handlers do. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-cxff-h4r6-fqgj): Affected, first two bullets; Suggested fix
- **Reach:** Account or added item. The attacker is an ordinary logged-in user who owns one knowledge base and has no access to the victim's. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-cxff-h4r6-fqgj): Summary; Lab verification, Setup
- **Impact:** Data or action. In the lab run the user exported another user's document text, deleted the document, removed a paragraph and changed its retrieval setting. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-cxff-h4r6-fqgj): Lab verification, request list
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [1Panel-dev/MaxKB repository security advisory GHSA-cxff-h4r6-fqgj — Batch document and paragraph endpoints trust caller-supplied object IDs (published 2026-12-11)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-cxff-h4r6-fqgj)
- [1Panel-dev/MaxKB repository security advisory GHSA-8vq2-738c-w75h — Cross-knowledge-base document export/delete and file read through batch and export handlers (published 2026-12-11)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-8vq2-738c-w75h)
- [1Panel-dev/MaxKB repository security advisory GHSA-9278-wqrm-vfcg — Cross-knowledge-base authorization bypass in batch_generate_related (published 2026-11-19)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-9278-wqrm-vfcg)
- [1Panel-dev/MaxKB repository security advisory GHSA-58cm-c5jq-96vf — cross-knowledge IDOR lets a normal user read and modify documents and paragraphs (published 2026-09-02)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-58cm-c5jq-96vf)
- [CVE-2026-77517 record (CNA GitHub_M, published 2026-09-21)](https://cveawg.mitre.org/api/cve/CVE-2026-77517)
- [1Panel-dev/MaxKB commit ca88fca — scope batch operations to authorized resources (2026-11-27)](https://github.com/1Panel-dev/MaxKB/commit/ca88fca39b76643f1c8345cb76335baeb72a4e6d)
- [1Panel-dev/MaxKB commit aabcfb3 — restrict export attachments to the authorized knowledge base (2026-11-27)](https://github.com/1Panel-dev/MaxKB/commit/aabcfb3dbeac5b57eca2375ed7b1ef2a77bb59b3)
- [1Panel-dev/MaxKB commit e907f10 — document and paragraph validation with knowledge_id checks (2026-07-06)](https://github.com/1Panel-dev/MaxKB/commit/e907f1052fb9c801e70ab39e26a83be52896a60a)
- [1Panel-dev/MaxKB release v2.10.9-lts — release notes, Security Fixes (published 2026-11-19)](https://github.com/1Panel-dev/MaxKB/releases/tag/v2.10.9-lts)
- [1Panel-dev/MaxKB release v2.10.11-lts — release notes, security fixes (in Chinese; published 2026-12-17)](https://github.com/1Panel-dev/MaxKB/releases/tag/v2.10.11-lts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
