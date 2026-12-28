# vLLM before 0.31.0 dropped the operator's --revision and --code-revision pins in secondary model, tokenizer, quantization and configuration lookups, so a deployment could load artifacts other than the reviewed revision

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: vLLM before 0.31.0 started with a model repository pinned to a chosen revision through --revision or --code-revision, where a secondary loader (processor and chat-template helpers, model configuration repair, FunAudioChat and Tarsier2 processors, generation-config fallback, AutoGPTQ and AutoAWQ metadata, tensorizer export) makes its own repository lookup. The qk_rope_head_dim configuration lookup is affected from 0.23.0 to before 0.28.0. No deployment, model repository or organisation is identified.

**Outside boundary:** The advisories do not describe anyone changing a repository to exploit the gap, and no malicious artifact, exploitation or victim is stated. The first fix pull request says it repairs the pin bypass and does not claim that mutable repositories or --trust-remote-code are safe by themselves. It credits Patch the Planet, a Trail of Bits and OpenAI collaboration, and says the flaw was discovered using GPT-5.5-Cyber; that discovery method is not assessed. Request-selected revisions and a served model redirecting vLLM to another checkpoint are separate related records. The fixed releases are not independently tested.

## Observation

Two vllm-project/vllm repository advisories published on 2026-12-11 describe secondary artifact lookups that ignored a revision the operator had pinned. GHSA-3hxx-64c2-p36x (severity medium, CVSS 3.1 5.9, CWE-345 and CWE-829) states that some model, tokenizer, quantization and configuration loaders performed secondary repository lookups without carrying the applicable revision from the primary model configuration, so a deployment could load artifacts that differ from the pinned revision; its title counts seven loaders, and it lists vllm before 0.31.0 as affected. GHSA-hp82-g9c8-wmwm (severity low, CVSS 3.1 3.7, CWE-345 and CWE-348) states that the model architecture configuration converter could fetch the raw model configuration when correcting qk_rope_head_dim without preserving the operator's selected revision, and lists 0.23.0 to before 0.28.0 as affected. Both name pull request 51446 (merged 2026-08-11, first released in 0.28.0), which explains that a deployment pinned to a reviewed commit could still read config.json and other files from the repository's changing default branch, and that with remote code enabled some lookups could also resolve Python outside the code pin. Its description reports focused tests failing without the fix and passing with it at each loader; it states that the processor and quantization tests use recording stubs in place of real downloads. Pull request 57461 (merged 2026-09-28) then corrected two of those lookups that used the wrong repository's revision, which made loading fail when model and tokenizer were pinned to different revisions; GHSA-3hxx-64c2-p36x lists 0.31.0 as its first fixed release. No CVE is listed for either advisory.

### Observed or reported sequence

1. An operator reviews a model repository at one revision and starts vLLM with --revision or --code-revision set to it (pull request 51446, 'What this fixes').
2. The primary load honours the pin, but a secondary loader reopens the repository for configuration, processor, quantization or export files without passing the revision (GHSA-3hxx-64c2-p36x, Details; GHSA-hp82-g9c8-wmwm, Details).
3. vLLM uses files from the repository's default branch in place of the reviewed ones, so later changes to that branch can alter the served model's settings or, where remote code is enabled, the code some loaders resolve (pull request 51446, 'What this fixes' and 'Why it matters').

### Controls reported as holding

- None observed. Pull request 51446 states that several secondary loaders honoured the primary model selection while fetching related files without the pin; the primary pin did not cover those lookups. vLLM 0.28.0 and 0.31.0 are listed as the fixed releases and were not independently tested.

## Related records

- Related record: [vllm-mm-processor-kwargs-code-revision-rce-cve-2026-114053](../vllm-mm-processor-kwargs-code-revision-rce-cve-2026-114053/README.md)
- Related record: [vllm-speculators-config-verifier-path-model-redirect-cve-2026-130684](../vllm-speculators-config-verifier-path-model-redirect-cve-2026-130684/README.md)
- Related record: [vllm-sentence-transformers-modules-json-path-escape-discloses-another-models-projection-weights-ghsa-3m4x-xvq8-j692](../vllm-sentence-transformers-modules-json-path-escape-discloses-another-models-projection-weights-ghsa-3m4x-xvq8-j692/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Advisory. Two vllm-project/vllm repository advisories published on 2026-12-11, neither listing a CVE, describe the same omission. GHSA-3hxx-64c2-p36x (severity medium, vllm before 0.31.0) states that some model, tokenizer, quantization and configuration loaders made secondary repository lookups without the revision the operator had pinned, so a deployment could load artifacts that differ from the pinned revision. GHSA-hp82-g9c8-wmwm (severity low, vllm 0.23.0 to before 0.28.0) states that the correction of the qk_rope_head_dim setting fetched the raw model configuration without the selected revision. Both weaken the same control, the operator's artifact revision pin, in the same way, so they form one record. The case is in scope as an AI dependency and supply-chain issue with models and their artifacts; it is not an unsafe deserialization case. The boundary is routed to Ro-5 (verification of artifacts admitted before load), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the vLLM entries there concern other defects); that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence. The advisories and the unit tests in the fix pull requests report no Unverified Artifact Admission Rate, Signature and Hash Verification Rate or Sandboxed Load and Install Rate, so they do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. The operator's revision pin applied to the main model load, but several secondary loaders looked up files without passing that revision. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-3hxx-64c2-p36x): Details section
- **Reach:** Account or added item. The published severity vector for the flaw is over the network and requires low privileges. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-3hxx-64c2-p36x): Severity field, CVSS 3.1 vector
- **Impact:** Data or action. Files from the repository's changing default branch could be loaded in place of the reviewed ones, replacing settings the operator had pinned. [Source](https://github.com/vllm-project/vllm/pull/51446): Section "What this fixes", first and second paragraphs
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [vllm-project/vllm repository security advisory GHSA-3hxx-64c2-p36x — Operator --revision / --code-revision pin silently dropped by seven secondary data / quantization / config loaders — artifact-integrity control bypass (published 2026-12-11)](https://github.com/vllm-project/vllm/security/advisories/GHSA-3hxx-64c2-p36x)
- [vllm-project/vllm repository security advisory GHSA-hp82-g9c8-wmwm — qk_rope_head_dim raw config correction bypasses --revision (published 2026-12-11)](https://github.com/vllm-project/vllm/security/advisories/GHSA-hp82-g9c8-wmwm)
- [vllm-project/vllm pull request 51446 — Preserve revision pins in secondary artifact loaders (merged 2026-08-11)](https://github.com/vllm-project/vllm/pull/51446)
- [vllm-project/vllm pull request 57461 — [Bugfix] Use the correct repository revision for secondary artifact loaders (merged 2026-09-28)](https://github.com/vllm-project/vllm/pull/57461)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
