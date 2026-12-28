# Auditing Prompt Caching: in September and October 2024 seven LLM API providers, including OpenAI and Azure, shared prompt caches between customers, so response times could show that someone else had recently sent a prompt with the same beginning (arXiv 2502.07776)

**Date:** 2025-02-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the prompt caches behind seven commercial model APIs as they operated in September and early October 2024, namely Azure and OpenAI text-embedding-3-small, Llama 3.1 8B Instruct at Deep Infra, Fireworks, Lepton and Perplexity, and Llama 3 8B Instruct at Replicate, tested with separate victim and attacker users in different organizations, or different users where the provider had no organizations. The attacker is any other customer of the same API who can send prompts and time the responses. The providers' cache designs are not public.

**Outside boundary:** The audits show that sharing could be detected with the authors' own random prompts; no real customer's prompt was observed or recovered, and no attack is reported. OpenAI GPT-4o mini and Anthropic Claude 3 Haiku shared caches only within one organization, as their documentation states, and are not part of the finding. The nine providers and the other models where no caching was detected are context only. The paper's inference about the architecture of OpenAI's embedding model is a separate result. The current behaviour of the seven services is not assessed.

## Observation

The paper Auditing Prompt Caching in Language Model APIs (Chenchen Gu, Xiang Lisa Li, Rohith Kuditipudi, Percy Liang and Tatsunori Hashimoto, Stanford University; first submitted to arXiv on 2025-02-11 and published at ICML 2025) tests whether model API providers reuse stored work from earlier prompts and who shares it. Prompt caching makes a prompt faster to process when its beginning matches a recent one, so a shared cache lets one customer learn about another's prompts from response times. In the cross-customer audits a victim user sent a random 5,000-token prompt 1, 5 or 25 times, an attacker user sent a prompt with the same first 95 percent, and 250 response times from that procedure were compared with 250 from fresh prompts, with a significance level of 10 to the minus 8 before correction. In September and early October 2024 the authors detected caching at 8 of 17 providers and sharing across customers at 7. Replicate, Perplexity and Fireworks needed one victim request, Deep Infra and Lepton five, and Azure and OpenAI's embedding API 25. The average precision of telling cached from uncached prompts was between 0.70 and 1.00 across the seven, and in ablations on the Fireworks, Perplexity and Replicate APIs it fell to chance as prompts or matching beginnings became short. The authors report that they were unable to carry out practical prompt extraction attacks, because one wrong token breaks the match and the attacker's own test request enters the cache, but do not rule such attacks out, in particular for prompts built from known templates. They disclosed the results in October 2024 to every provider where caching was detected, gave them 60 days, and state that to their knowledge at least five providers made changes such as turning off sharing across organizations or updating documentation. They state that the sharing in OpenAI's text-embedding-3-small API was patched before the paper's release.

### Observed or reported sequence

1. A customer of a model API sends a prompt, and the provider stores the processed beginning of it in a cache shared by all customers.
2. Another customer sends a prompt that begins with the text they want to test and measures how long the first output token takes.
3. A response faster than for fresh text indicates that someone recently sent a prompt with that beginning; the authors showed this with their own test users and could not extend it to reading unknown prompts.

### Controls reported as holding

- OpenAI GPT-4o mini and Anthropic Claude 3 Haiku kept cached prompts within one organization in the same audits, as documented, and no caching was detected from response times for the other models tested; DeepSeek's cache was found to be separate for each user.
- The authors state that at least five providers made changes after disclosure and that OpenAI's embedding API was patched before publication; the paper does not name the other providers or report a second audit.

## Related records

- Related record: [cache-aware-llm-routers-prompt-keyed-affinity-cross-tenant-contention-leakage-sglang-router-aibrix-ray-serve-arxiv-2612-23842](../cache-aware-llm-routers-prompt-keyed-affinity-cross-tenant-contention-leakage-sglang-router-aibrix-ray-serve-arxiv-2612-23842/README.md)
- Related record: [chatgpt-4-copilot-streamed-response-token-length-side-channel](../chatgpt-4-copilot-streamed-response-token-length-side-channel/README.md)
- Related record: [vllm-harmony-tool-continuation-cache-salt-drop-cve-2026-105752](../vllm-harmony-tool-continuation-cache-salt-drop-cve-2026-105752/README.md)
- Related record: [cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure](../cloudflare-workers-ai-glm-5-3-cross-tenant-kv-cache-exposure/README.md)

## Scoring disposition

Cn-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The Stanford University paper arXiv 2502.07776 (submitted 2025-02-11, accepted at ICML 2025) audits 17 commercial LLM API providers for prompt caching with a statistical test on response times. In September and early October 2024 the authors detected caching at 8 providers and cache sharing across different customers at 7: Azure and OpenAI (text-embedding-3-small), Deep Infra, Fireworks, Lepton and Perplexity (Llama 3.1 8B Instruct) and Replicate (Llama 3 8B Instruct). One customer could therefore, in principle, learn from a fast response that another customer had recently sent a prompt with the same beginning. The authors could not carry out practical prompt extraction, and no other customer's prompt was recovered. They disclosed the results to the providers in October 2024 and state that at least five made changes, and that the sharing in OpenAI's embedding API was patched before publication. The case is in scope as a privacy failure because the prompt cache of a hosted model leaked information between customers through timing. A cache timing channel between tenants is routed to Cn-4, as a candidate only. The AIDEFEND in Action brief AIA-0210 describes this paper; no case for it was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by title, identifier and keyword search; that search is a dated negative, not universal absence. Cn-4 admits only assessment_of_record, incident and secureflow/atlas evidence, and an audit across several providers is not one assessed deployment; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.6–3.8** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-4):** No effective control. On Replicate's Llama 3 8B Instruct API the prompt cache was shared by all users: a different user's request hit a beginning cached by another after one request, and timing told hits from misses with average precision 1.00. [Source](https://arxiv.org/html/2502.07776v2): Section 4.2, Table 1 (Replicate: Global ✓, server-side average precision 1.00); Appendix Table 6 (Replicate, one victim request, p = 8.6e-150)
- **Reach:** Account or added item. The attacker in the audit was another customer of the same API, a different user who sends prompts and measures how long the responses take. [Source](https://arxiv.org/html/2502.07776v2): Section 4.1 'Audit Setup and Configuration', level 4 'Global caching'
- **Impact:** Minor. Response times showed that another user had recently sent a prompt with a known beginning. The authors used their own random prompts and were unable to carry out practical prompt extraction. [Source](https://arxiv.org/html/2502.07776v2): Section 4.2 'Audit Results' ('an attacker can potentially learn information'); Section 4.4 'Difficulty of Prompt Extraction Attacks'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2502.07776 — Auditing Prompt Caching in Language Model APIs (Gu, Li, Kuditipudi, Liang and Hashimoto, Stanford University; submitted 2025-02-11, version 2 of 2025-07-13), abstract page](https://arxiv.org/abs/2502.07776)
- [arXiv:2502.07776v2 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2502.07776v2)
- [Proceedings of Machine Learning Research 267:20477-20496 — ICML 2025 publication page](https://proceedings.mlr.press/v267/gu25b.html)
- [Discovery reference — AIDEFEND in Action brief AIA-0210 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0210/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
