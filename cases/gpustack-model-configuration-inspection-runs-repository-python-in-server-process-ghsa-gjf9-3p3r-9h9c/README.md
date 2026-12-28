# GPUStack ran Python code supplied by a model repository inside its server process while inspecting the model's configuration, before the model served any request (2.0.0 to before 2.3.1)

**Date:** 2026-11-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a GPUStack server from 2.0.0 to before 2.3.1 evaluating or scheduling a model from a repository that carries its own Python code. The principal is a user allowed to submit models, which from 2.2.0 includes an organization owner without platform administrator rights and in earlier affected versions is limited to platform administrators; alternatively an authorized administrator evaluates a malicious or compromised repository. No deployment or model repository is identified.

**Outside boundary:** This is a maintainer advisory; no CVE, reproduction, exploitation or victim is stated. The affected loading paths differ by version, and the advisory does not name the functions or list which path exists in which release. The inference engines that GPUStack starts, and their own handling of repository code when a model is served, are not assessed here. The fixed release was not independently tested.

## Observation

GPUStack is an open-source manager for GPU clusters that serves AI models through engines such as vLLM and SGLang. The maintainers' advisory GHSA-gjf9-3p3r-9h9c, published on 2026-11-11 (severity critical, CWE-94, CVSS 3.1 9.1), states that the server could execute Python code from a model repository while inspecting the model's configuration during evaluation or scheduling. The loaders it used could enable trust_remote_code, either through the model's backend parameters or directly in the scheduling code. Execution happened in the GPUStack server process and did not need the model to start serving. The advisory gives the possible effects as access to server-side credentials and application data, changes to platform state and disruption of the service. Direct use needs permission to submit models and control over the repository's content; from 2.2.0 an organization owner can meet that without being a platform administrator. A deployment is also exposed when an authorized administrator evaluates or deploys a malicious or compromised repository. Earlier affected versions loaded ModelScope configuration on the server under the backend trust settings; later ones also enabled repository code in scheduling without an explicit --trust-remote-code parameter, so removing that parameter is not a complete workaround. Version 2.3.1 is listed as fixed: it reads configuration JSON as data and builds metadata from locally installed classes, without importing Python from the repository.

### Observed or reported sequence

1. A model repository carries Python code beside its configuration.
2. A user allowed to submit models points GPUStack at the repository, or an administrator evaluates or deploys it.
3. To evaluate or schedule the model, the server loads its configuration with repository code enabled, in some paths without the --trust-remote-code parameter.
4. The repository's Python code runs in the GPUStack server process with that process's permissions, before the model serves a request.

### Controls reported as holding

- None observed. The advisory describes no control that stopped the code, and states that removing --trust-remote-code from the backend parameters is not a complete workaround.
- The advisory lists 2.3.1 as fixed; it was not independently tested and is not an observed held control.

## Related records

- Related record: [gpustack-loopback-trust-authentication-bypass-cve-2026-102895](../gpustack-loopback-trust-authentication-bypass-cve-2026-102895/README.md)
- Related record: [hugging-face-transformers-config-json-sparsity-config-format-executes-model-supplied-python-file-cve-2026-10614](../hugging-face-transformers-config-json-sparsity-config-format-executes-model-supplied-python-file-cve-2026-10614/README.md)
- Related record: [hugging-face-transformers-local-directory-custom-generate-runs-without-trust-remote-code-cve-2026-12499](../hugging-face-transformers-local-directory-custom-generate-runs-without-trust-remote-code-cve-2026-12499/README.md)
- Related record: [unsloth-studio-model-selection-trust-remote-code-arbitrary-code-execution](../unsloth-studio-model-selection-trust-remote-code-arbitrary-code-execution/README.md)
- Related record: [unsloth-model-loader-model-type-code-injection-cve-2026-93348](../unsloth-model-loader-model-type-code-injection-cve-2026-93348/README.md)
- Related record: [vllm-mm-processor-kwargs-code-revision-rce-cve-2026-114053](../vllm-mm-processor-kwargs-code-revision-rce-cve-2026-114053/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Advisory. The GPUStack maintainers' repository advisory GHSA-gjf9-3p3r-9h9c (published 2026-11-11, severity critical, no CVE) states that the server could execute Python code supplied by a model repository while it inspected the model's configuration during evaluation or scheduling, because its configuration loaders could enable trust_remote_code, in some paths without the operator setting that option. The code ran with the permissions of the GPUStack server process, before the model served any request. The advisory describes the mechanism and the fix and publishes no reproduction, deployment, exploitation or victim. The case is in scope as an AI supply-chain issue with models and their files: what runs is Python code that comes with a model repository, reached through the platform's own model admission step, and not a weight file. The boundary is routed to Ro-5, the check of a model before it is loaded, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms GPUStack, trust_remote_code and config.json; that product and keyword search is a dated negative, not universal absence. The entries there that mention trust_remote_code concern Unsloth Studio and ChromaDB. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence, but under the library's scoring rule a maintainer's description of a mechanism with no published run carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. Repository code needs the trust-remote-code setting, but scheduling paths enabled it themselves without that parameter while the server inspected a model's configuration. [Source](https://github.com/gpustack/gpustack/security/advisories/GHSA-gjf9-3p3r-9h9c): 'Affected versions', second paragraph; 'Workarounds', second paragraph
- **Reach:** Account or added item. An organization owner allowed to submit models can supply a malicious repository, or an administrator must evaluate or deploy one. [Source](https://github.com/gpustack/gpustack/security/advisories/GHSA-gjf9-3p3r-9h9c): 'Impact', second and third paragraphs
- **Impact:** Full control. Python code from the model repository executes with the permissions of the GPUStack server process. [Source](https://github.com/gpustack/gpustack/security/advisories/GHSA-gjf9-3p3r-9h9c): 'Summary', second paragraph; 'Impact', first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [gpustack/gpustack repository security advisory GHSA-gjf9-3p3r-9h9c — GPUStack model configuration evaluation executes repository Python in the server (published 2026-11-11)](https://github.com/gpustack/gpustack/security/advisories/GHSA-gjf9-3p3r-9h9c)
- [GPUStack README at tag v2.3.0 — product overview and architecture](https://github.com/gpustack/gpustack/blob/v2.3.0/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
