# vLLM 0.10.2 to before 0.35.0 followed folder paths in an embedding model's modules.json outside the model directory, so a served model could draw on another model's projection weights and return their effect through /v1/embeddings

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: vLLM 0.10.2 to before 0.35.0 serving a Sentence-Transformers embedding or pooling model whose repository the operator does not control, on a host where the vLLM process can also read other model directories. Reaching weights requires another Sentence-Transformers Dense module with matching tensor names and declared shape. No deployment, operator or model publisher is identified.

**Outside boundary:** No CVE, exploitation or victim is stated. The advisory does not claim code execution or free reading of any file: an ordinary checkpoint yields nothing, and only the out_features value of a JSON file, plus whether a path exists and its type, can be learned from other files. The symlink route needs a delivery method that keeps symlinks, such as git clone or a tarball. The advisory reports the escapes as verified but publishes no run, output or trial count. Release 0.35.0 was not independently tested. The related records concern other model-artifact and path defects and are listed for navigation only.

## Observation

The vllm-project/vllm repository advisory GHSA-3m4x-xvq8-j692 (published 2026-12-08, severity medium, CVSS 3.1 4.3, CWE-22 and CWE-59) states that vLLM treats each path value in a served model's modules.json as a folder and joins it onto the model directory without checking that the result stays inside. An absolute path, a parent-directory path or a symlink shipped in the repository can each lead outside. Two effects follow. First, the loader takes the Dense projection layer's weights from the named folder and applies that layer to every embedding, so another Sentence-Transformers model's projection matrix on the same host comes back through /v1/embeddings; on a shared host this could be another tenant's proprietary layer. Second, the out_features value of a config.json file at the chosen place, or of any JSON file reached through a symlink, is copied into an HTTP 400 error, and the loader's behaviour reveals whether a path exists and what type it is. The advisory adds that /invocations reaches both without an API key. It lists 0.10.2 to before 0.35.0 as affected and 0.35.0 as patched. The fix, pull request 61430 (merged 2026-11-24), rejects absolute and parent-directory paths and checks where symlinks lead before reading settings or weights.

### Observed or reported sequence

1. A model author publishes an embedding or pooling model whose modules.json names a folder outside the repository, by absolute path, parent-directory path or symlink (advisory, Details, 'Three escapes').
2. An operator serves that model with vLLM 0.10.2 to before 0.35.0 on a host that also stores other models; the loader joins the path without a containment check and reads the other folder's settings and Dense weights (advisory, Details and 'Weight channel').
3. The loaded projection layer is applied to every embedding, so its effect is returned to clients through /v1/embeddings (advisory, Summary and 'Weight channel').
4. Separately, a request with an invalid dimensions value returns the out_features value of the chosen config.json in an HTTP 400 message (advisory, 'Config value channel').

### Controls reported as holding

- None observed on this path. The advisory notes that the only filter in the loader checks a different field that the model author also writes, and that a symlink check existed elsewhere in vLLM but was not applied here. The path check in vLLM 0.35.0 was not independently tested.

## Related records

- Related record: [vllm-speculators-config-verifier-path-model-redirect-cve-2026-130684](../vllm-speculators-config-verifier-path-model-redirect-cve-2026-130684/README.md)
- Related record: [vllm-secondary-artifact-loaders-drop-operator-revision-pin-ghsa-3hxx-64c2-p36x-ghsa-hp82-g9c8-wmwm](../vllm-secondary-artifact-loaders-drop-operator-revision-pin-ghsa-3hxx-64c2-p36x-ghsa-hp82-g9c8-wmwm/README.md)
- Related record: [audio8-tts-onnx-runtime-manifest-model-path-traversal-cve-2026-122159](../audio8-tts-onnx-runtime-manifest-model-path-traversal-cve-2026-122159/README.md)
- Related record: [kserve-model-agent-gcs-s3-object-key-path-traversal-overwrites-shared-model-volume-cve-2026-147437](../kserve-model-agent-gcs-s3-object-key-path-traversal-overwrites-shared-model-volume-cve-2026-147437/README.md)
- Related record: [sglang-weight-transfer-endpoints-unauthenticated-peer-enrollment-model-weight-disclosure-and-replacement-cve-2026-15978](../sglang-weight-transfer-endpoints-unauthenticated-peer-enrollment-model-weight-disclosure-and-replacement-cve-2026-15978/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Advisory. The vllm-project/vllm repository advisory GHSA-3m4x-xvq8-j692 (published 2026-12-08, severity medium, no CVE listed) states that vLLM 0.10.2 to before 0.35.0 reads modules.json from the served model repository and joins each entry's path onto the model directory with no containment check. The author of an untrusted embedding or pooling model can therefore point the loader at another Sentence-Transformers model on the same host, whose projection weights are then applied to every embedding and come back through /v1/embeddings, and can have one value from a JSON file elsewhere on the host echoed in an error message. The advisory states that absolute, relative and symlink escapes were all verified and that the reporter confirmed that an outside path could influence the loaded projection weights. The case is in scope as an AI dependency and supply-chain issue with models and their artifacts, because a model artifact decides which files the server loads; it is not an unsafe deserialization case. The boundary is routed to Ro-5 (checking artifacts before load) and Cn-1 (the data boundary between models on one host), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the vLLM entries there concern other defects); that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence, and Cn-1 admits the first three. A maintainer advisory without a published run or an admission measurement does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. Path values in modules.json were joined onto the model path with no containment check, although vLLM's snapshot code already refuses symlinked path components. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-3m4x-xvq8-j692): Summary, first paragraph; Details, 'Guard asymmetry'
- **Reach:** Account or added item. The operator must first serve an embedding or pooling model whose repository the attacker wrote. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-3m4x-xvq8-j692): Impact, first sentence
- **Impact:** Data or action. Another model's projection weights on the same host are loaded and their effect returned through the embeddings route; the reporter confirmed an outside path influenced the loaded weights. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-3m4x-xvq8-j692): Summary, second paragraph; Details, 'Weight channel'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [vllm-project/vllm repository security advisory GHSA-3m4x-xvq8-j692 — vLLM Sentence-Transformers Dense Module Loader modules.json path Element Directory Traversal Information Disclosure Vulnerability (published 2026-12-08)](https://github.com/vllm-project/vllm/security/advisories/GHSA-3m4x-xvq8-j692)
- [vllm-project/vllm pull request 61430 — [Security] Contain Sentence Transformers module files (merged 2026-11-24)](https://github.com/vllm-project/vllm/pull/61430)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
