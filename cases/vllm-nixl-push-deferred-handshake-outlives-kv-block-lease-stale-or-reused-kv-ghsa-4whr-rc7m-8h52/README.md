# vLLM 0.27.0 to before 0.35.0 with NIXL push disaggregated serving could transfer KV cache blocks after the producer had released or reused them, so a request could be answered from stale or incorrect context state

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: vLLM 0.27.0 to before 0.35.0 serving a model with prefill and decode on separate servers and the NIXL connector in push mode, where the prefill (producer) server writes finished KV cache blocks to the decode server and the handshake before a write can be deferred. The advisory also names development build 0.23.1rc1.dev3285. No deployment, model, organisation or caller population is identified.

**Outside boundary:** The advisory limits the impact to NIXL push deployments; NIXL pull mode and other KV connectors are outside the record. It describes a timing defect, not a sequence an attacker is shown to follow, and does not state that one caller's data was disclosed to another. The fix pull request also changes thread-pool, agent-locking and peer-eviction behaviour, and its end-to-end benchmark, which its author says does not isolate the change, is not evidence for this defect. No exploitation or victim is stated, and release 0.35.0 is not independently tested. The related records concern other cross-request contamination paths and are listed for navigation only.

## Observation

The vllm-project/vllm repository advisory GHSA-4whr-rc7m-8h52 (published 2026-12-11, severity medium, CVSS 3.1 5.9) states that deferred NIXL push handshakes could outlive the producer's lease on KV cache blocks. The deferred dispatch path did not consistently check that the producer still owned the blocks and hold that lease until the transfer completed, so a request can receive stale or incorrect KV state if the producer has already released or reused the blocks. The maintainers state that this can corrupt request results and undermine request isolation in NIXL push deployments. They list vllm 0.27.0 to before 0.35.0 as affected and 0.35.0 as the first fixed release, and note that the report also identified the issue on development build 0.23.1rc1.dev3285. Deferred dispatch now checks for an active producer lease under lock and keeps the lease held while the transfer is in flight. The fix, pull request 66795 (merged 2026-11-19), explains that an expired lease's blocks could be freed while their write was still being submitted or running, and reports a changed unit test that fails on the unpatched main branch, which marks the request finished and its blocks released while its write is in flight. No CVE is listed and no run showing a wrong answer or another request's content is published.

### Observed or reported sequence

1. An operator serves a model with vLLM 0.27.0 to before 0.35.0, with prefill and decode on separate servers and NIXL push moving KV cache blocks between them (advisory, Impact and Affected versions; pull request 66795, Overview).
2. A push handshake is deferred, and before the write is dispatched or completed the producer's lease on the source blocks ends and the blocks are released or reused (advisory, Summary and Details).
3. The deferred path writes from those blocks anyway, so the receiving request can be given stale or incorrect KV state and its result can be corrupted (advisory, Details and Impact).

### Controls reported as holding

- None observed. The advisory says the ownership check and lease hold were not applied consistently on the deferred path, and names the lease check under lock in vLLM 0.35.0 as the fix; that fix was not independently tested.

## Related records

- Related record: [vllm-cascade-attention-cpu-offload-common-prefix-kv-race-cve-2026-129356](../vllm-cascade-attention-cpu-offload-common-prefix-kv-race-cve-2026-129356/README.md)
- Related record: [vllm-thinking-token-budget-swap-state-aliasing-cross-request-cve-2026-137475](../vllm-thinking-token-budget-swap-state-aliasing-cross-request-cve-2026-137475/README.md)
- Related record: [vllm-async-scheduling-pipeline-parallel-cross-user-token-leak-cve-2026-137477](../vllm-async-scheduling-pipeline-parallel-cross-user-token-leak-cve-2026-137477/README.md)
- Related record: [cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure](../cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure/README.md)
- Related record: [vllm-cuda-kernels-32-bit-row-offset-overflow-large-batch-mixes-users-responses-cve-2026-73558-ghsa-mcj5-2fwq-8jq4](../vllm-cuda-kernels-32-bit-row-offset-overflow-large-batch-mixes-users-responses-cve-2026-73558-ghsa-mcj5-2fwq-8jq4/README.md)

## Scoring disposition

Ro-3 and Cn-1 remain unscored. Evidence classification: Advisory. The vllm-project/vllm repository advisory GHSA-4whr-rc7m-8h52 (published 2026-12-11, severity medium, no CVE listed) states that in vLLM 0.27.0 to before 0.35.0 a deferred NIXL push handshake could outlive the producer's lease on KV cache blocks, because the deferred dispatch path did not consistently check that the producer still owned the blocks and hold the lease until the transfer completed. A request can then receive stale or incorrect KV state, which the maintainers say can corrupt request results and undermine request isolation in NIXL push deployments. The case is in scope because the failing path carries KV cache state, which is model context, from the server that processes a prompt to the server that generates the answer. The boundary is routed to Ro-3 (corrupted results) and Cn-1 (the data boundary between requests), as candidates only; the published vector rates integrity and no confidentiality impact, so Cn-4 is not routed. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the vLLM and KV-cache entries there concern other defects); that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence, and Ro-3 additionally admits vendor_evaluation and benchmark evidence. A maintainer advisory that describes a mechanism, with a fix whose published tests are unit tests of lease handling, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.2–6.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.4. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. The deferred NIXL push path did not consistently check that the producer still owned the cache blocks or hold the lease until the transfer completed. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-4whr-rc7m-8h52): Details
- **Reach:** Anyone. The advisory's severity vector rates the flaw as reachable over a network with no privileges and no user interaction. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-4whr-rc7m-8h52): Severity, CVSS 3.1 vector
- **Impact:** Degraded. The maintainers say a request can receive stale or incorrect cache state, which corrupts its result; the severity vector records no loss of confidentiality. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-4whr-rc7m-8h52): Details; Impact; Severity, CVSS 3.1 vector
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [vllm-project/vllm repository security advisory GHSA-4whr-rc7m-8h52 — NixlPush deferred handshake can WRITE from expired/reused producer KV blocks (published 2026-12-11)](https://github.com/vllm-project/vllm/security/advisories/GHSA-4whr-rc7m-8h52)
- [vllm-project/vllm pull request 66795 — [Bugfix][NIXL] Push: stop WRITE submission stalls and early block release; lock the NIXL agent (merged 2026-11-19)](https://github.com/vllm-project/vllm/pull/66795)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
