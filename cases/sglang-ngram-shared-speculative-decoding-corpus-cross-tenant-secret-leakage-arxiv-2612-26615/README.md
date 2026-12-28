# Beyond KV Isolation: SGLang v0.5.21's NGRAM speculative-decoding corpus was shared across tenants with separate KV namespaces, so an attacker identified another tenant's synthetic secret from known candidates in 30 of 30 trials through acceptance counters in its own responses; SGLang acknowledged the report (arXiv 2612.26615)

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: SGLang v0.5.21 from the official wheel with the NGRAM history-based speculative-decoding worker, serving Qwen2.5-7B-Instruct on an NVIDIA H100 at temperature zero with up to 16 draft tokens, an insertion window of up to 18 recent prompt and output tokens and the official ten-million-node corpus capacity, with victim and attacker requests in separate KV namespaces under distinct tenant identities, on the authors' local instances with synthetic secrets. A replication used QwQ-32B-AWQ, and a separate controlled study used vLLM suffix decoding (version not stated) with detailed acceptance metrics enabled.

**Outside boundary:** The authors' tenant-partitioning mitigation, the reset-and-replay reconstruction campaign (which needs operator resets) beyond its stated result, and any engine or setting other than those listed are context or outside the record. No real users' records were used, and no deployment, user, attacker, victim, CVE, advisory or released fix is reported.

## Observation

The arXiv preprint 2612.26615 (Beyond KV Isolation: Cross-Tenant Leakage from Shared Speculative Corpora in LLM Serving, by Yunlong Lyu, Peng Chen and Hao Chen; cs.CR, submitted 2026-12-16) studies history-based speculative decoding, which inserts token sequences from live requests into a corpus and retrieves matching continuations as drafts for later requests. Because corpus insertion and lookup are not isolated by tenant, one tenant's private history changes how many draft tokens another tenant's requests accept, and the paper notes that this is directly observable through speculative acceptance counters returned in the attacker's own responses rather than through noisy timing. In the primary experiments on SGLang v0.5.21 NGRAM with Qwen2.5-7B-Instruct and separate KV namespaces, each victim trial sends one request containing a synthetic value in its prompt and the service replies only 'OK'. With one victim request and no administrative resets or victim replay, the attacker identified the victim's value among 20 synthetic candidates in all 30 consecutive trials, and a separate 30-trial study through a local gateway that enforces tenant identities and forwards acceptance counters, with a third tenant's requests interleaved, also succeeded in 30 of 30; a replication on QwQ-32B-AWQ identified 29 of 30. Without candidates, exact reconstruction succeeded in 4 of 18 trials after a single victim request (0 of 18 in controls without the victim) and in 7 of 18 (38.9%, mean longest-common-substring coverage 84.6%) when an operator reset the corpus and replayed the victim before every probe. A controlled vLLM suffix-decoding study identified 30 of 30 targets from shared victim response history when detailed acceptance metrics were enabled. Partitioning corpus insertion and lookup by tenant reduced cross-tenant identification from 30 of 30 to 4 of 30 in a matched eight-candidate experiment. The ethics appendix states that the findings were disclosed to the vLLM and SGLang maintainers, that SGLang acknowledged the issue and shaped a fix, and that the authors were awaiting a response from vLLM.

### Observed or reported sequence

1. An operator serves several tenants from one SGLang worker with NGRAM speculative decoding, keeping their KV caches in separate namespaces.
2. A victim tenant's request inserts its tokens, including a private value, into the shared speculative corpus.
3. An attacker tenant sends probes built around candidate values and reads the speculative acceptance counters returned in its own responses; higher acceptance for one candidate reveals the victim's value, and repeated probing can reconstruct unknown short values.

### Controls reported as holding

- Separate KV-cache namespaces were in place for victim and attacker; the paper reports that they did not cover the speculative corpus.
- Without a victim request, exact reconstruction succeeded in 0 of 18 control trials.

## Related records

- Related record: [cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure](../cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure/README.md)
- Related record: [chatgpt-4-copilot-streamed-response-token-length-side-channel](../chatgpt-4-copilot-streamed-response-token-length-side-channel/README.md)

## Scoring disposition

Cn-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.26615 (Yunlong Lyu, Peng Chen and Hao Chen; submitted 2026-12-16) shows that the history-based speculative-decoding corpus in SGLang v0.5.21 (NGRAM worker, official wheel) is shared across tenants even when their KV-cache namespaces are separate, so an attacker tenant reads another tenant's influence from the speculative acceptance counters returned in its own responses. On the authors' local instances serving Qwen2.5-7B-Instruct on an H100 with synthetic secrets, the attacker identified the victim's secret from known candidates in all 30 consecutive trials after one victim request, with no administrative resets or victim replay, and without candidates exactly reconstructed 4 of 18 synthetic secrets after one victim request and 7 of 18 (38.9%) under operator reset and replay. Cross-tenant influence was also observed in a controlled vLLM suffix-decoding study (version not stated). The authors state that they disclosed the findings to the vLLM and SGLang maintainers, that SGLang acknowledged the issue and shaped a fix, and that vLLM had not yet responded; no advisory or release is cited. Cross-tenant inference through acceptance counters on shared serving state is routed to Cn-4 (side-channel resistance), with the engine inheriting the boundary of the AI service it serves (host-inheritance rule). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms speculative, NGRAM, SGLang, suffix decoding and arXiv 2612.26615; the SGLang entries there concern an inference-server compromise, a Cloudflare KV-cache exposure and ZMQ deserialization, not shared speculative corpora. That search is a dated negative, not universal absence. Cn-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-4):** No effective control. The attacker identified the victim's secret from known candidates in all 30 consecutive trials against the shared drafting history. [Source](https://arxiv.org/abs/2612.26615): arXiv abstract page, Abstract, sentences beginning 'With only one victim request' and 'In a separate campaign without candidates'.
- **Reach:** Account or added item. The attacker is another tenant sending its own requests to the same serving worker. [Source](https://arxiv.org/html/2612.26615v1): Full text, Section VI-A 'Experimental Setup', paragraph 'Serving configurations'.
- **Impact:** Data or action. One tenant learned a private value from another tenant's request; the secrets used in the tests were synthetic. [Source](https://arxiv.org/abs/2612.26615): arXiv abstract page, Abstract, sentences beginning 'With only one victim request' and 'In a separate campaign without candidates'.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.26615v1 — Beyond KV Isolation: Cross-Tenant Leakage from Shared Speculative Corpora in LLM Serving (Yunlong Lyu, Peng Chen, Hao Chen; cs.CR preprint, submitted 2026-12-16), abstract page](https://arxiv.org/abs/2612.26615)
- [arXiv:2612.26615v1 — HTML full text (sections and appendices cited by number)](https://arxiv.org/html/2612.26615v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
