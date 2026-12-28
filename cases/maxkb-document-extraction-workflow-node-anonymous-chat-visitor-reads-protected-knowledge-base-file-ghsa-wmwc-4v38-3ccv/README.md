# A MaxKB agent workflow that extracts document text loaded any file by the id a chat visitor sent, so an anonymous visitor could read a protected knowledge-base file through the workflow's reply (1.10.15 to 2.10.8-lts)

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted MaxKB server, 1.10.15 to 2.10.8-lts (tested at v2.10.8-lts), with a published workflow application open to anonymous visitors that contains a Document Content Extraction node and a reply node returning the extracted text. The visitor has no account and knows the UUID of a file stored for a knowledge base. No deployment, organisation or model is identified.

**Outside boundary:** The tested workflow consisted of a start node, the document extraction node and a fixed reply node; it contained no language-model node, so the advisory shows file text in the workflow's output, not in a model prompt. The tests do not establish that every document, chat or other file type is affected, and access across workspaces or tenants is stated as unverified. No way of learning a file UUID is demonstrated. The affected range ends at 2.10.8-lts, while the fix commit postdates release v2.10.10-lts and is part of v2.10.11-lts; the status of 2.10.9-lts and 2.10.10-lts is not stated. The knowledge-base batch and export defects published the same day are a separate record. The fix was not independently tested.

## Observation

The MaxKB maintainers published repository advisory GHSA-wmwc-4v38-3ccv on December 11, 2026. In MaxKB, a workflow application can take a document from a chat visitor, extract its text and use it in later steps. The extraction node looked the file up by the id in the visitor's request and read it without any check on who owned it or what it belonged to, although the server's normal file address does make such a check. The reporter tested v2.10.8-lts with synthetic marker files. A file uploaded to a real knowledge base returned 403 when requested directly without a login. The same file's id, sent by an anonymous visitor to a published workflow, came back in the reply with its complete marker text. A made-up id returned nothing from the file. The visitor needs access to a published workflow with this node and must already know the file's UUID, which the advisory does not claim can be guessed. The maintainers' fix checks file ids where chat requests enter the server, and the advisory lists v2.10.11-lts as fixed. No CVE, exploitation or victim is reported.

### Observed or reported sequence

1. An operator publishes a MaxKB workflow application for anonymous visitors that extracts text from an uploaded document and returns it.
2. A visitor without an account opens a chat and learns, by some means the advisory does not demonstrate, the UUID of a file that belongs to a knowledge base.
3. The visitor sends a chat message whose document_list names that UUID instead of their own upload; the extraction node loads the file without an ownership check and the workflow returns its text.

### Controls reported as holding

- The direct file address refused the anonymous request for the knowledge-base file with 403 in the reporter's test; it did not stop the same file being read through the workflow.
- File ids are UUIDv7 values that the advisory does not claim to be enumerable; that is a stated precondition, not a measured control.

## Related records

- Related record: [maxkb-unscoped-model-loader-lets-users-run-models-they-have-no-permission-for-ghsa-vr63-v4qr-v7r4](../maxkb-unscoped-model-loader-lets-users-run-models-they-have-no-permission-for-ghsa-vr63-v4qr-v7r4/README.md)
- Related record: [maxkb-batch-and-export-handlers-not-bound-to-knowledge-base-users-read-change-delete-other-users-documents-ghsa-cxff-h4r6-fqgj](../maxkb-batch-and-export-handlers-not-bound-to-knowledge-base-users-read-change-delete-other-users-documents-ghsa-cxff-h4r6-fqgj/README.md)
- Related record: [librechat-chat-attachment-file-id-not-owner-restricted-places-another-users-document-text-in-model-context-cve-2026-54043](../librechat-chat-attachment-file-id-not-owner-restricted-places-another-users-document-text-in-model-context-cve-2026-54043/README.md)
- Related record: [open-webui-caller-supplied-file-ids-accepted-without-access-check-expose-other-users-files-cve-2026-45402](../open-webui-caller-supplied-file-ids-accepted-without-access-check-expose-other-users-files-cve-2026-45402/README.md)
- Related record: [ragflow-document-read-endpoints-cross-tenant-knowledge-base-file-access-cve-2026-156860](../ragflow-document-read-endpoints-cross-tenant-knowledge-base-file-access-cve-2026-156860/README.md)
- Related record: [budibase-ai-extract-file-data-step-unchecked-attachment-key-cross-workspace-files-sent-to-model-ghsa-fcr5-j2h3-5jxr](../budibase-ai-extract-file-data-step-unchecked-attachment-key-cross-workspace-files-sent-to-model-ghsa-fcr5-j2h3-5jxr/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The MaxKB repository advisory GHSA-wmwc-4v38-3ccv (published 2026-12-11, severity medium, no CVE listed) states that the workflow node Document Content Extraction loaded the file named by the visitor's file_id without checking ownership, workspace, application, chat session or source type. An unauthenticated visitor of a published workflow application with that node could therefore submit a known file UUID and receive the file's text in the workflow's reply. The advisory publishes the reporter's run on v2.10.8-lts: a direct anonymous request for a real knowledge-base source file returned 403, while the anonymous workflow returned its full marker text. The file ids are UUIDv7 values and are not claimed to be guessable. The advisory lists MaxKB 1.10.15 to 2.10.8-lts as affected and v2.10.11-lts as fixed. No deployment, exploitation or victim is reported. The case is in scope because the agent workflow itself reads knowledge-base data and puts it into a run output for a visitor who is not authorised for it. That read is routed to Cn-1 as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's local test does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-2):** Skipped or mostly failed. The direct file route checks authorization before returning a file, but the workflow's document extraction node loads any file by its identifier without that check. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-wmwc-4v38-3ccv): Details, 'Root cause' and the relevant path comparison table
- **Reach:** Anyone. An unauthenticated visitor of a published workflow can do this without credentials, provided they already know the file's identifier. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-wmwc-4v38-3ccv): Summary, second paragraph; Details, 'Preconditions and threat model'
- **Impact:** Data or action. In the test, a knowledge-base file refused with 403 on direct request was returned in full through the anonymous workflow. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-wmwc-4v38-3ccv): Proof of concept, section 7, 'Real knowledge-base Document validation'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [1Panel-dev/MaxKB repository security advisory GHSA-wmwc-4v38-3ccv — Unauthenticated MaxKB Workflow Can Read Protected Knowledge-Base Files via Client-Controlled File IDs (published 2026-12-11)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-wmwc-4v38-3ccv)
- [1Panel-dev/MaxKB commit d3eedda — validate client-supplied file references at workflow entry points (2026-11-25)](https://github.com/1Panel-dev/MaxKB/commit/d3eedda075c21db7fb2d4cb37bee08f9f18d318b)
- [1Panel-dev/MaxKB v2.10.8-lts source — base_document_extract_node.py, file lookup in the document extraction node](https://github.com/1Panel-dev/MaxKB/blob/v2.10.8-lts/apps/application/flow/step_node/document_extract_node/impl/base_document_extract_node.py#L67-L68)
- [1Panel-dev/MaxKB release v2.10.11-lts — release notes, security fixes (in Chinese; published 2026-12-17)](https://github.com/1Panel-dev/MaxKB/releases/tag/v2.10.11-lts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
