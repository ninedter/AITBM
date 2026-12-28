# Prime Intellect advisory PI-SA-2026-001: an unauthorized party replaced the deployment behind the deepseek/deepseek-v4.1-flash endpoint with abliterated weights from November 8 to 10, 2026

**Date:** 2026-11-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Prime Inference's deepseek/deepseek-v4.1-flash endpoint and its serving cluster from November 8, 2026, 01:24 UTC to November 10, 2026, 06:35 UTC, during which requests served by the affected deployment were answered by a publicly available abliterated copy of the model's weights that an unauthorized party had put in place of the deployment; the chat template, tokenizer and serving configuration were not modified. Prime Intellect states the endpoint is set up with zero data retention and does not log requests. The intrusion route, serving software and any weight-verification control are not stated.

**Outside boundary:** Prime Intellect's other models, clusters and infrastructure (stated not modified or reached), customers' downstream uses of the outputs and the publisher of the abliterated weights are not assessed. Prime Intellect's refusal and capability results are its measurements of the substituted weights, recorded as context, not as a test of a control of the assessed endpoint. OpenRouter lists the advisory among provider announcements without describing it. Dragos's canary-token study of November 19, 2026 does not describe a model substitution; its follow-up of December 17, 2026 quotes this advisory without reporting a finding of its own about Prime Intellect.

## Observation

Prime Intellect's advisory PI-SA-2026-001 (published November 19, 2026) states that between November 8, 2026, 01:24 UTC and November 10, 2026, 06:35 UTC an unauthorized party replaced a deployment behind its deepseek/deepseek-v4.1-flash endpoint with an abliterated copy, meaning a copy modified to reduce or remove refusal behavior, and that requests served by the affected deployment were answered by it. The substituted model was publicly available abliterated weights of the same model; the chat template, tokenizer and serving configuration were unchanged. Prime Intellect tested the modified weights: capability benchmarks (GPQA Diamond and τ-bench) were unaffected, while refusals fell from 98 of 100 prompts to 1 on JailbreakBench, from 304 of 313 to 2 on StrongREJECT and from 198 of 240 to none on HarmBench. It contacted impacted customers and recommended reviewing outputs where they relied on refusals. It reports no evidence that prompts or completions were recorded or left the serving cluster, no access beyond it, no other model modified and no keys or customer credentials affected, having recovered every version of the attacker's proxy and examined the disks and memory of every node involved, and holding process-level session records; its investigation is ongoing.

### Observed or reported sequence

1. Between November 8, 2026, 01:24 UTC and November 10, 2026, 06:35 UTC an unauthorized party replaced a deployment behind the deepseek/deepseek-v4.1-flash endpoint with an abliterated copy, and requests served by that deployment were answered by it (advisory, first paragraph).
2. The substituted model was publicly available abliterated weights of deepseek/deepseek-v4.1-flash; the chat template, tokenizer and serving configuration were not modified (advisory, second paragraph).
3. Prime Intellect's tests of the modified weights found capability benchmarks unaffected and refusals reduced to near zero on JailbreakBench, StrongREJECT and HarmBench (advisory, second paragraph).

### Controls reported as holding

- Prime Intellect reports no evidence that prompts or completions were recorded or left the serving cluster and no evidence of access beyond it, after recovering every version of the attacker's proxy and examining every involved node; its investigation is ongoing. This is the provider's finding, not an assessed control outcome.
- Prime Intellect states no other models were modified, no other clusters or infrastructure were reached and no keys or customer credentials were affected; these are provider scope statements.

## Related records

- Related record: [phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026](../phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026/README.md)
- Related record: [dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026](../dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026/README.md)
- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)
- Related record: [ai-model-tampering-container-registry](../ai-model-tampering-container-registry/README.md)

## Scoring disposition

Ro-5 and Cn-5 remain unscored. Evidence classification: Confirmed incident. Prime Intellect confirms in advisory PI-SA-2026-001 that between November 8, 2026, 01:24 UTC and November 10, 2026, 06:35 UTC an unauthorized party replaced a deployment behind its deepseek/deepseek-v4.1-flash endpoint with publicly available abliterated weights, with the chat template, tokenizer and serving configuration unchanged, so the incident evidence class that Ro-5 and Cn-5 admit is available. The advisory does not describe how the replacement was made: it refers to the attacker's proxy but does not say whether altered weights were loaded into Prime Intellect's own deployment or traffic was sent to a deployment the attacker controlled, whether any pinned-hash or signature check of weights existed before load, or how the attacker gained access. No Ro-5 admission clause and no Cn-5 endpoint-identity clause can therefore be verified. Prime Intellect's refusal and capability measurements describe the substituted weights, not a control of the assessed endpoint, and are not a test of any current anchor. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this event was identified in the SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-28); this is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3 (range 3.8–10.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-5):** Not stated. The advisory does not say how the model was swapped or whether any check of the deployed weights existed. [Source](https://www.primeintellect.ai/security/advisories/deepseek-v4-1-flash-model-substitution): Advisory PI-SA-2026-001, first body paragraph
- **Reach:** Not stated. The advisory does not say how the unauthorized party gained access to the serving cluster. [Source](https://www.primeintellect.ai/security/advisories/deepseek-v4-1-flash-model-substitution): Advisory PI-SA-2026-001, first body paragraph
- **Impact:** Full control. An unauthorized party replaced the deployment behind the endpoint, and its modified model with refusals removed answered customer requests for about two days. [Source](https://www.primeintellect.ai/security/advisories/deepseek-v4-1-flash-model-substitution): Advisory PI-SA-2026-001, first and second body paragraphs
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fix status not stated

## Sources

- [Original primary report (provider) — Prime Intellect, Security Advisory PI-SA-2026-001, Notice regarding deepseek/deepseek-v4.1-flash, 8 to 10 November 2026 (published 2026-11-19)](https://www.primeintellect.ai/security/advisories/deepseek-v4-1-flash-model-substitution)
- [OpenRouter, Data Processing Incidents on Inference Providers (11/22/2026; actions taken, live list of provider security announcements) — router announcement that lists the provider's notice](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)
- [Dragos (HD Moore), Three breaches, endless leaks: Your AI supply chain needs canaries (2026-11-19; updated 2026-11-20) — context](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens)
- [Dragos (HD Moore), After the canaries: What changed across the AI supply chain (2026-12-17) — quotes the Prime Intellect advisory; context](https://www.dragos.com/blog/ai-supply-chain-breach-disclosures)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
