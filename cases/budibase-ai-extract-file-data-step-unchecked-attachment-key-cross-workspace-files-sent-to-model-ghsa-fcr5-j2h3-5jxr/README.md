# Budibase up to 4.5.0: the AI file-extraction automation step read any attachment key it was given, so a builder in one workspace could send another workspace's or tenant's file to a language model

**Date:** 2026-12-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Budibase (@budibase/server up to 4.5.0) with an automation that uses the EXTRACT_FILE_DATA AI step with an attachment as its source, a shared application bucket holding the files of several workspaces or tenants, and a language model configured for the workspace. The principal is a builder or automation author whose rights are limited to one workspace. No deployment, organisation or model provider is identified.

**Outside boundary:** No CVE, exploitation or victim is stated. The published test stubbed the object store and the model, so a full Budibase and MinIO deployment, a live model's answer and an actual cross-tenant read are not shown. The attacker must know or obtain the target object's key; the advisory does not say how keys could be learned. Other Budibase advisories and the step's URL source are not covered. The fixed release was read as source code but not run.

## Observation

The Budibase repository security advisory GHSA-fcr5-j2h3-5jxr (published 2026-12-21, severity high, CVSS 3.1 7.7, CWE-639 and CWE-863) concerns the EXTRACT_FILE_DATA automation step, which sends a file to a language model and returns structured data. Budibase stores the attachments of all workspaces and tenants in one shared S3 or MinIO bucket and separates them by key prefix. The row attachment route refuses a key outside the caller's workspace, and another path verifies signed addresses; the AI step did neither and passed the supplied key to the object store reader, which only rejects dot path segments. The step also trusted the file extension supplied by the caller, so a text file declared as an image was encoded into an image message and one declared as a PDF was uploaded to the model provider. The advisory's component-level test, run on commit 869d3c8 (v4.6.0-cloud.1) with stubbed storage and model, returned success for both branches with a sentinel file belonging to workspace B in the model request, while the workspace check used elsewhere returned false for the same key. The advisory lists @budibase/server up to 4.5.0 as affected and 4.6.0 as patched. In the v4.6.0 source the step validates the key with the workspace check before reading and works out the file type from the stored object.

### Observed or reported sequence

1. A builder limited to workspace A creates an automation with the EXTRACT_FILE_DATA AI step and supplies an attachment whose key points to an object of workspace B, or of another tenant, in the shared bucket.
2. The step reads the object without checking the key against workspace A's prefix, and uses the caller's declared extension to treat it as an image or a PDF.
3. The file's bytes are placed in an image message or uploaded as a file to the language model configured for workspace A, exposing the content to that provider and to the automation's output.

### Controls reported as holding

- None observed on the AI step. The workspace key check used by the row attachment route returned false for workspace B's key in the same test, but the step did not call it.
- The version 4.6.0 source adds that check to the step; this was read in the code and not independently tested.

## Related records

- Related record: [maxkb-document-extraction-workflow-node-anonymous-chat-visitor-reads-protected-knowledge-base-file-ghsa-wmwc-4v38-3ccv](../maxkb-document-extraction-workflow-node-anonymous-chat-visitor-reads-protected-knowledge-base-file-ghsa-wmwc-4v38-3ccv/README.md)
- Related record: [librechat-chat-attachment-file-id-not-owner-restricted-places-another-users-document-text-in-model-context-cve-2026-54043](../librechat-chat-attachment-file-id-not-owner-restricted-places-another-users-document-text-in-model-context-cve-2026-54043/README.md)
- Related record: [orbit-ai-gateway-chat-file-ids-cross-tenant-document-read-and-decryption-cve-2026-150647](../orbit-ai-gateway-chat-file-ids-cross-tenant-document-read-and-decryption-cve-2026-150647/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The Budibase maintainers' repository advisory GHSA-fcr5-j2h3-5jxr (published 2026-12-21, severity high, no CVE listed) states that the EXTRACT_FILE_DATA AI automation step passed the caller's attachment key straight to the object store without checking that the key belongs to the caller's workspace. All workspaces and tenants keep their attachments in one shared bucket, separated only by key prefix, so a builder limited to one workspace who knows an object's key could have another workspace's or tenant's file read and placed in a message to, or uploaded to, the language model configured for the builder's own workspace. The advisory publishes output from a component-level test that ran the step's own code with a stubbed object store and a stubbed model: a file seeded for workspace B was read from a workspace A context and appeared in the model request. It was not a full Budibase deployment and no live model answered. The case is in scope because the missing check lets data enter a model's active context for a principal who is not authorised to read it. Another workspace's files reaching the model are routed to Cn-1 (data boundaries), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a component-level test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The AI extraction step omitted the workspace key check that the row attachment route enforces, and passed the supplied key straight to the object store. [Source](https://github.com/Budibase/budibase/security/advisories/GHSA-fcr5-j2h3-5jxr): Details, Root Cause, items 1 and 3
- **Reach:** Account or added item. The attacker is a builder or automation author whose rights are limited to one workspace and who knows the target file's key. [Source](https://github.com/Budibase/budibase/security/advisories/GHSA-fcr5-j2h3-5jxr): Impact
- **Impact:** Data or action. In a component test the step read another workspace's file and placed its contents in the model request. [Source](https://github.com/Budibase/budibase/security/advisories/GHSA-fcr5-j2h3-5jxr): Proof of concept, Observed Output
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Budibase/budibase repository security advisory GHSA-fcr5-j2h3-5jxr — Cross-Workspace and Cross-Tenant Arbitrary Object Store Read in EXTRACT_FILE_DATA Automation Step (published 2026-12-21)](https://github.com/Budibase/budibase/security/advisories/GHSA-fcr5-j2h3-5jxr)
- [Budibase/budibase source at tag v4.6.0 — packages/server/src/automations/steps/ai/extract.ts (step with the workspace key check)](https://github.com/Budibase/budibase/blob/v4.6.0/packages/server/src/automations/steps/ai/extract.ts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
