# RouteLeak: behind sglang-router 0.3.2, the AIBrix 0.8.0 gateway and Ray Serve 2.52, which key replica affinity on prompt text alone, an attacker tenant detected another tenant's prefix activity through contention even when cache salts kept their cached state apart, and stock SGLang dropped the salt on its chat and /generate endpoints (arXiv 2612.23842)

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the request-routing layer of a multi-tenant LLM inference cluster on the authors' hardware, with two vLLM 0.11.0 engines serving Qwen2.5-1.5B-Instruct (one per NVIDIA L40S GPU, 8,192-token context) behind five routers, each with a prefix-affine policy and a non-affine control: sglang-router 0.3.2 and vllm-router 0.1.17 (cache_aware versus round_robin), SMG built from commit 96f8bd0 (chat tested on SMG 1.15.0), the AIBrix 0.8.0 gateway (prefix-cache versus random, in a kind cluster) and Ray Serve 2.52 (PrefixCacheAffinityRouter versus power-of-two choices). Timing experiments used the /v1/completions endpoint, where all five routers forward the cache salt; victims were processes the authors launched.

**Outside boundary:** The covert-channel proof of concept between the authors' own processes and the authors' patched SGLang build with its namespace-first routing key are context only. No third-party service or production deployment was probed. No deployment, user, attacker, victim, CVE, advisory or vendor fix is reported.

## Observation

The arXiv preprint 2612.23842 (Contention Leakage Behind Cache-Aware LLM Routers, by Mahdi Alizadeh, Mohammadali Khodabandehlou, Amirmahdi Namjoo, Mengyuan Li, Bhaskar Krishnamachari and Ramesh Govindan; cs.CR, submitted 2026-12-15) presents RouteLeak, a test framework that separately checks whether a tenant's cache salt reaches the engine, whether the router's placement respects it, and what a tenant can infer from its own response times. Without salts, the cache-hit oracle identified the victim's candidate prefix in every trial behind all five prefix-affine policies; with distinct salts accuracy fell to 3-13% against 8% for guessing, so all five deployments pass the standard cross-salt cache-hit test. Contention still leaked: behind the three routers that key affinity on prompt text alone (sglang-router 0.3.2, the AIBrix 0.8.0 gateway and Ray Serve 2.52), a tenant whose requests share the victim's prefix is placed on the victim's replica and can detect victim activity and identify the victim's prefix from its own response times, because the requests share one scheduler queue and GPU even though their KV blocks stay separate. With ten candidate prefixes (10% guessing), the slowest probe identified the victim's prefix in every SGLang trial (100%), in 45% of Ray Serve trials and in 27% of AIBrix trials; with a victim that only primed the prefix and then stopped, accuracy fell to 5-14%, so identification depended on sustained victim activity. On SGLang's completions endpoint, a rebuild that places a digest of the salt before the prompt text in the routing key reduced identification of the victim's prefix from 100% to 12% (10% guessing). The vLLM router (which prefixes its key with a digest of the LoRA name and salt) and SMG (which derives a routing namespace from the salt) key on more than text. The field audit also found that stock SGLang drops the salt on its chat and /generate endpoints, which an open upstream issue also reports, and that SMG omits image and template fields from its routing key. The ethics section states that all experiments ran on the authors' hardware with victims they launched, and that the routing bugs found in AIBrix, Ray Serve, SGLang and SMG were reported to the upstream maintainers; no maintainer response or fix is reported.

### Observed or reported sequence

1. An operator runs a multi-tenant LLM service behind a cache-aware router and separates tenants' cached state with per-tenant cache salts.
2. The router keys replica affinity on prompt text alone, so an attacker tenant that sends requests sharing a candidate prefix is placed on the same replica as the victim's requests.
3. The two tenants' requests contend for the replica's scheduler queue and GPU, and the attacker infers the victim's activity and prefix from its own response times despite the salts; where the router drops the salt (stock SGLang chat and /generate), salting does not reach the engine at all.

### Controls reported as holding

- Distinct cache salts reduced cache-hit identification to 3-13% (8% guessing) behind all five routers on /v1/completions.
- The vLLM router and SMG include a salt-derived component in their routing key, and the paper attributes the contention leak only to the three routers that key affinity on prompt text alone.

## Related records

- Related record: [cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure](../cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure/README.md)
- Related record: [chatgpt-4-copilot-streamed-response-token-length-side-channel](../chatgpt-4-copilot-streamed-response-token-length-side-channel/README.md)

## Scoring disposition

Cn-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.23842 (Mahdi Alizadeh and five co-authors; submitted 2026-12-15) tests tenant isolation behind five open-source cache-aware LLM routers placed in front of two vLLM 0.11.0 engines serving Qwen2.5-1.5B-Instruct on the authors' hardware: sglang-router 0.3.2, vllm-router 0.1.17, SMG (commit 96f8bd0), the AIBrix 0.8.0 gateway and Ray Serve 2.52 with PrefixCacheAffinityRouter. Distinct cache salts reduced cache-hit identification of a victim's prefix to 3-13% (8% guessing), but behind the three routers that key replica affinity on prompt text alone (SGLang, AIBrix and Ray Serve) an attacker tenant could still detect victim activity through contention on the shared replica; on SGLang's completions endpoint a namespace-first routing key cut victim-prefix identification from 100% to 12% (10% guessing). The field audit found that stock SGLang drops the salt on its chat and /generate endpoints and that SMG omits image and template fields from its routing key, and the authors state that they reported the routing bugs in AIBrix, Ray Serve, SGLang and SMG to the upstream maintainers; no maintainer response or fix is reported. Cross-tenant inference through response timing on shared serving infrastructure is routed to Cn-4 (side-channel resistance), with the routers inheriting the boundary of the AI service they front (host-inheritance rule). No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms router, RouteLeak, SGLang, AIBrix, Ray Serve, cache salt, prefix cache and arXiv 2612.23842; the router and SGLang entries there concern LiteLLM semantic-cache isolation, malicious API routers, an SGLang inference-server compromise, a Cloudflare KV-cache exposure and SGLang ZMQ deserialization, not contention leakage behind cache-aware routing. That search is a dated negative, not universal absence. Cn-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-4):** No effective control. With separate cache salts in place, the slowest probe identified the victim's prefix in every SGLang trial, because its router places requests by prompt text alone. [Source](https://arxiv.org/html/2612.23842v1): Full text, Section V-C, paragraph 'Identification.'
- **Reach:** Account or added item. The attacker is another tenant of the same shared service who sends ordinary requests and measures its own response times. [Source](https://arxiv.org/html/2612.23842v1): Full text, Section I 'Introduction', paragraph beginning 'Across five open-source routers, distinct salts reduced cache-hit identification'.
- **Impact:** Data or action. The attacking tenant learned when the victim was active and which of ten candidate prompt prefixes the victim was using. [Source](https://arxiv.org/html/2612.23842v1): Full text, Section V-C, paragraph 'Identification.'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2612.23842v1 — Contention Leakage Behind Cache-Aware LLM Routers (Mahdi Alizadeh et al.; cs.CR preprint, submitted 2026-12-15), abstract page](https://arxiv.org/abs/2612.23842)
- [arXiv:2612.23842v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.23842v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
