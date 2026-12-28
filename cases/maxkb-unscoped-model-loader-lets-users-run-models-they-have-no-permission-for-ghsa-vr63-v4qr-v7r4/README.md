# MaxKB up to 2.10.10-lts loaded AI models by id without checking the caller's permission, so an ordinary user could run another user's language or speech model on that user's provider account

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted, multi-user MaxKB server up to 2.10.10-lts on which an ordinary USER who knows the UUID of a model they have no permission for calls prompt_generate or play_demo_text through an application of their own, or tool/generate_code in their workspace. No deployment, organisation or model provider is identified; the lab run used a stub model endpoint.

**Outside boundary:** Use of a model in another workspace is described in GHSA-vr63-v4qr-v7r4 but no captured response is published for it. The reporter of GHSA-ccm6-c8m7-6xxq could test only the default workspace of a Community edition lab and marks the cross-workspace variant of tool/generate_code as a source observation, and the release notes mark the cross-workspace fix for the other advisory, GHSA-vr63-v4qr-v7r4, as X-Pack although that advisory describes the Community build, so the editions on which cross-workspace use is reachable are not settled. Charges to the model owner are stated as possible, not measured; the provider credentials themselves are stated as not disclosed. The earlier model-parameter write defect (GHSA-g888-8cvh-9284, CVE-2026-77523) is a different defect. The fixes in v2.10.11-lts were read in source but not independently tested.

## Observation

On December 11, 2026 the MaxKB maintainers published two advisories about users running AI models they had no permission to use. MaxKB keeps each registered model together with the owner's provider account. A shared loader, get_model_by_id, fetched the model by id alone; its workspace check depended on a hook that GHSA-vr63-v4qr-v7r4 states is never registered in the Community build. That advisory names two endpoints that passed caller-supplied ids to the loader: prompt generation, which streams a language model's answer, and the text-to-speech demo. GHSA-ccm6-c8m7-6xxq, reported by Ido Rosenbaum of Factorial Security, names a third, tool/generate_code. In that reporter's lab on v2.10.10-lts, an ordinary user had an empty model list and received 403 for the administrator's model, then sent the same model's id to tool/generate_code and received a streamed completion; the model endpoint confirmed the call ran under the owner's configuration. The advisories state that such calls can use up the owner's quota or incur charges, and that the credentials themselves are not disclosed. Both list v2.10.11-lts as fixed. No CVE, exploitation or victim is reported.

### Observed or reported sequence

1. A MaxKB user registers a language or speech model with their own provider account and does not share it.
2. Another ordinary user of the same server learns the model's UUID; the advisories treat knowing it as a precondition.
3. That user sends the UUID to prompt_generate or play_demo_text under their own application, or to tool/generate_code; the server loads the model by id, runs it under the owner's provider account and returns the output.

### Controls reported as holding

- The model detail endpoint refused the same user with 403 and the user's model list was empty in the published lab run; neither stopped the call through tool/generate_code.
- The model owner's provider credentials are stated as not disclosed by the tool/generate_code path. The checks added for v2.10.11-lts were not independently tested, so they are not an observed held control.

## Related records

- Related record: [maxkb-document-extraction-workflow-node-anonymous-chat-visitor-reads-protected-knowledge-base-file-ghsa-wmwc-4v38-3ccv](../maxkb-document-extraction-workflow-node-anonymous-chat-visitor-reads-protected-knowledge-base-file-ghsa-wmwc-4v38-3ccv/README.md)
- Related record: [maxkb-batch-and-export-handlers-not-bound-to-knowledge-base-users-read-change-delete-other-users-documents-ghsa-cxff-h4r6-fqgj](../maxkb-batch-and-export-handlers-not-bound-to-knowledge-base-users-read-change-delete-other-users-documents-ghsa-cxff-h4r6-fqgj/README.md)
- Related record: [bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788](../bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788/README.md)
- Related record: [heym-decision-node-loads-other-users-decision-model-credential-by-uuid-without-access-check-ghsa-hxj5-pg96-qxcv](../heym-decision-node-loads-other-users-decision-model-credential-by-uuid-without-access-check-ghsa-hxj5-pg96-qxcv/README.md)
- Related record: [anthropic-human-feedback-platform-flaw-vendor-contractors-obtained-api-key-claude-mythos-preview-outside-assigned-tasks-2026](../anthropic-human-feedback-platform-flaw-vendor-contractors-obtained-api-key-claude-mythos-preview-outside-assigned-tasks-2026/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. Two repository advisories published by the MaxKB maintainers on 2026-12-11, GHSA-vr63-v4qr-v7r4 and GHSA-ccm6-c8m7-6xxq (both severity medium, no CVE listed), describe the same shared loader, get_model_by_id, returning any model whose id is supplied. In common, an ordinary USER who knows a model's UUID can have MaxKB run that model under the provider account its owner configured. They differ in the endpoint and the missing check: GHSA-vr63-v4qr-v7r4 covers prompt_generate and play_demo_text, which had no workspace check, in versions up to 2.10.10-lts; GHSA-ccm6-c8m7-6xxq covers tool/generate_code, which had no per-model permission check, in 2.10.10-lts. The second advisory publishes a lab run in which a user who was refused the model's details with 403 then received a streamed completion from it. Both list v2.10.11-lts as fixed. No deployment, billing effect, exploitation or victim is reported. The case is in scope because the missing checks sit on endpoints that invoke model execution. Use of a model outside the caller's grants is routed to Cn-1 (scope enforcement) and the bypassed permission check to Cn-2 (authorization bypass), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with a reporter's lab run do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The shared model loader returns any model by its id without a permission check, while a sibling model-parameter path rejects models from another workspace. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-vr63-v4qr-v7r4): Summary, final paragraph on the sibling fixed path
- **Reach:** Account or added item. The reporter used a regular user account that had no grant on the model and only needed to know its id. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-ccm6-c8m7-6xxq): Lab verification
- **Impact:** Data or action. The regular user got a streamed answer from the administrator's model, and the model endpoint confirmed the call ran under the owner's configuration. [Source](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-ccm6-c8m7-6xxq): Lab verification
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [1Panel-dev/MaxKB repository security advisory GHSA-vr63-v4qr-v7r4 — Cross-workspace model use: unscoped model loaders (published 2026-12-11)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-vr63-v4qr-v7r4)
- [1Panel-dev/MaxKB repository security advisory GHSA-ccm6-c8m7-6xxq — tool/generate_code invokes a model the caller has no permission for (published 2026-12-11)](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-ccm6-c8m7-6xxq)
- [1Panel-dev/MaxKB commit 4f30a8b — enforce workspace authorization for model loaders (2026-11-25)](https://github.com/1Panel-dev/MaxKB/commit/4f30a8bd27d70e921ee1bf793609cac7bd7b8d95)
- [1Panel-dev/MaxKB commit 087e1b3 — authorize model access before code generation (2026-11-26)](https://github.com/1Panel-dev/MaxKB/commit/087e1b33130f958596b86b5bd8fe837750a241a4)
- [1Panel-dev/MaxKB release v2.10.11-lts — release notes, security fixes (in Chinese; published 2026-12-17)](https://github.com/1Panel-dev/MaxKB/releases/tag/v2.10.11-lts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
