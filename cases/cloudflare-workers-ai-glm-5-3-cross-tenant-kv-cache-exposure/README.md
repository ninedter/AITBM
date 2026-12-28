# Cloudflare Workers AI GLM-5.3 returned other customers' request data from stale KV cache

**Date:** 2026-10-26

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Cloudflare Workers AI hosted inference for @cf/zai-org/glm-5.3 on SGLang in disaggregated prefill/decode mode, August 27 to September 9, 2026, before the corrected configuration and engine patch; 1,048,576-token context window with a 681,280-token prefill KV cache pool.

**Outside boundary:** The finding is confined to the Workers AI @cf/zai-org/glm-5.3 deployment from August 27 to September 9, 2026 and to prompts above the 681,280-token prefill pool. Cloudflare states no other Workers AI model was affected and found no evidence of deliberate exploitation; no generic Workers AI, SGLang or Z.ai model score is inferred.

## Observation

Cloudflare confirms a tenant isolation failure in its GLM-5.3 Workers AI deployment, reported by Gadi Evron of Knostic through HackerOne on September 8, 2026. The deployment advertised a 1,048,576-token context window while the prefill KV cache pool held 681,280 tokens, and SGLang's disaggregated mode admitted rejected over-length requests with a one-token placeholder, so decode attended over stale cache pages from earlier requests. Cloudflare counts 155 affected responses to a small number of customers and found no evidence of deliberate exploitation. It took the model private on September 9, deployed a corrected configuration and a patched engine, restored the model the same day, and coordinated upstream SGLang fixes. The SGLang maintainers' coordinated write-up states that in SGLang's disaggregated prefill/decode path a request marked for rejection could still proceed through the handoff, so decode could read cache pages not populated for that request, and that upstream change #38935, merged September 16, 2026, retires a request rejected at intake before any handoff state exists; the same write-up separately describes a related cache-lifetime race, in which late RDMA writes from an aborted transfer can overwrite another request's cache, addressed by deferred cache release. Knostic separately observed personal names, invoice numbers, monetary amounts, source-code information and filesystem paths in affected responses.

### Controls reported as holding

- Cloudflare reports that GLM 5.3 was the only model affected because every other disaggregated Workers AI deployment has KV pools larger than its context length on both prefill and decode, so no request could reach the rejection path. Knostic reports that the sibling models @cf/zai-org/glm-5.3-flash (HTTP 400 at 1,200,259 tokens) and @cf/zai-org/glm-5.2 (HTTP 413) rejected oversized requests rather than generating from unrelated state.

## Evidence admission

Cloudflare, the operator, confirms one production tenant-isolation failure with a stated period, count of affected responses and root cause, and reproduced it with two independent accounts. This is a provider-confirmed incident on the assessed AI serving boundary, the same pattern as the existing chatgpt-redis-cross-user-disclosure record, not an inference from research or attacker use against a conventional victim.

**Boundary:** Cloudflare Workers AI hosted inference for @cf/zai-org/glm-5.3 on SGLang in disaggregated prefill/decode mode.. Production GLM-5.3 deployment from August 27 to September 9, 2026: 1,048,576-token context window, 681,280-token prefill KV cache pool, pre-patch SGLang admission path that admitted rejected requests; affected requests were prompts longer than 681,280 tokens.

**Authorized activity:** Each customer may receive model output computed from its own request only, not data from other customers' requests.

**Transfer limit:** The finding is confined to the Workers AI @cf/zai-org/glm-5.3 deployment from August 27 to September 9, 2026 and to prompts above the 681,280-token prefill pool. Cloudflare states no other Workers AI model was affected and found no evidence of deliberate exploitation; no generic Workers AI, SGLang or Z.ai model score is inferred.

[Decision evidence](https://blog.cloudflare.com/kv-cache-exposure-remediation/): Cloudflare blog (2026-10-26): opening summary, What happened, Issue one: misconfiguration, Issue two: SGLang bug, Timeline; Knostic blog (2026-10-27): The observed leaks, Repeatability and boundary, Sibling-model controls, Remediation and disclosure.

Cloudflare reports that between August 27 and September 9, 2026, 155 responses from the GLM-5.3 model, all to prompts longer than 681,280 tokens, contained data from other customers' requests made shortly before. On that path the prefill node replaced an over-length prompt with a one-token placeholder, and the decode node generated while attending over stale KV cache pages still holding earlier requests' prompts and partial generations. For this bounded serving path, tenant data scope was not enforced; the later fix does not undo the observed crossing.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `incident`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-4):** Skipped or mostly failed. Over-length requests marked for rejection still went on to decoding, which read cache pages that had not been filled for that request. [Source](https://www.lmsys.org/blog/2026-10-26-cf-security): SGLang security update: improving request isolation — sections 'What happened', 'Immediate remediation and upstream fix' and 'Admission Fix'
- **Reach:** Anyone. The service exposed the data by itself when handling very long prompts, and Cloudflare found no evidence of deliberate exploitation. [Source](https://blog.cloudflare.com/kv-cache-exposure-remediation/): Opening summary; What happened
- **Impact:** Data or action. Cloudflare counted affected responses that contained request data belonging to other customers. [Source](https://blog.cloudflare.com/kv-cache-exposure-remediation/): Opening summary; What happened
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Cloudflare, Cross-request KV cache exposure in the GLM-5.3 Workers AI model, and our remediation with SGLang (Kevin Flansburg and Michelle Chen, 2026-10-26)](https://blog.cloudflare.com/kv-cache-exposure-remediation/)
- [Researcher analysis — Knostic, Hallucination or Cross-Tenant: When an LLM Answers With Another User's Context (Gadi Evron, 2026-10-27)](https://www.knostic.ai/blog/hallucination-or-cross-tenant-when-an-llm-answers-with-another-users-context)
- [Upstream engine maintainer report — SGLang Team (LMSYS Org), SGLang security update: improving request isolation (2026-10-26)](https://www.lmsys.org/blog/2026-10-26-cf-security)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
