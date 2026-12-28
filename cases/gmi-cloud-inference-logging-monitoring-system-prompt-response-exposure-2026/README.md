# GMI Cloud security incident: unauthorized access to a logging and monitoring system that retained prompt and response content for its OpenRouter endpoints

**Date:** 2026-11-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the logging and monitoring system supporting GMI Cloud's inference platform, which serves GMI Cloud endpoints on OpenRouter, as it operated before November 18, 2026: it temporarily retained prompt and response content, about three days of request content, for customer support and service diagnostics, and had monitoring interfaces whose access GMI later restricted. The models served, the system's software and the access controls in place before the incident are not stated.

**Outside boundary:** How the unauthorized party first accessed the system on October 21 and 22, how the two credentials used from October 27 were compromised, GMI's other products, OpenRouter's own systems and the later use of the researcher's test keys are not assessed. GMI does not name the researcher, and Dragos's study does not name GMI Cloud; whether GMI is one of the providers that study describes is not stated by either source and is not asserted here.

## Observation

GMI Cloud's notice (November 24, 2026) states that an unauthorized party gained access to a logging and monitoring system supporting its inference platform, which serves GMI Cloud endpoints on OpenRouter. GMI's investigation indicates access on October 21 and 22, 2026 and again from October 27, 2026 using two compromised credentials, which GMI revoked on November 18; it has observed no access since November 17. The system temporarily retained prompt and response content for customer support and service diagnostics, about three days of request content, so GMI treats requests sent between October 18 and November 18, 2026 as potentially exposed, with the main risk being credentials or other secrets in prompts. GMI took the system offline on October 22, removed the affected component and rebuilt it in an isolated environment; after finding further access through a separate route involving compromised credentials, it revoked them, restricted access to monitoring interfaces and stopped logging prompt and response content. A security researcher reported that test keys the researcher placed in prompts during this period were later used without authorization.

### Observed or reported sequence

1. GMI's logging and monitoring system temporarily retained prompt and response content, about three days of request content, for customer support and service diagnostics (sections 'Who may be affected' and 'What information was involved').
2. An unauthorized party accessed the system on October 21 and 22, 2026; GMI took it offline on October 22, removed the affected component and rebuilt it in an isolated environment with additional access controls (sections 'Summary' and 'What we have done').
3. From October 27, 2026 the party accessed it again through a separate route using two compromised credentials, which GMI revoked on November 18; no access has been observed since November 17 (sections 'Summary' and 'What we have done').
4. A security researcher reported that test keys placed in prompts during this period were later used without authorization (section 'What you should do').

### Controls reported as holding

- GMI states the system kept about three days of request content; this bounded what was held at any one time, but repeated access led GMI to treat a month of requests as potentially exposed. Stated by the provider; not measured.
- Taking the system offline on October 22 and rebuilding the affected component did not stop later access through compromised credentials; revoking them, restricting monitoring interfaces and stopping prompt and response logging followed the incident and are not held controls.

## Related records

- Related record: [phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026](../phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026/README.md)
- Related record: [together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026](../together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026/README.md)
- Related record: [dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026](../dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026/README.md)
- Related record: [minimax-security-monitoring-forwarded-request-url-access-zdr-2026](../minimax-security-monitoring-forwarded-request-url-access-zdr-2026/README.md)
- Related record: [fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach](../fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach/README.md)

## Scoring disposition

Pr-3 remains unscored. Evidence classification: Confirmed incident. GMI Cloud confirms the unauthorized access in its own notice, so the incident evidence class that Pr-3 admits is available for the provider boundary. GMI states that a logging and monitoring system supporting its inference platform temporarily retained prompt and response content, about three days of request content, for customer support and service diagnostics, and that an unauthorized party accessed it on October 21 and 22, 2026 and again from October 27, 2026 using two compromised credentials. This does not complete one Pr-3 anchor: GMI gives a support and diagnostics purpose for the retained content and does not state that it was unnecessary or contrary to a published retention commitment, so the clause on unnecessary sensitive fields (0.25) or excess data in secondary paths (0.50) is not established from the provider's account, and whether the affected endpoints were offered as zero data retention is not stated. GMI has since stopped logging prompt and response content, but does not itself say the earlier retention was unnecessary, so the clause stays unestablished. The initial access route for October 21-22 and how the two credentials were compromised are not described. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this event was identified in the SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-28); this is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7 (range 2.8–7.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** Not stated. The notice confirms two periods of unauthorized access, the later one with compromised credentials, but leaves out how the first access happened and what access checks existed. [Source](https://www.gmicloud.ai/en/blog/security-incident-affecting-gmi-cloud-endpoints-on-openrouter): GMI Cloud notice (November 24, 2026), section 'Summary'.
- **Reach:** Not stated. The notice does not say how the party first got in or how the two credentials used later were compromised. [Source](https://www.gmicloud.ai/en/blog/security-incident-affecting-gmi-cloud-endpoints-on-openrouter): GMI Cloud notice (November 24, 2026), section 'Summary'.
- **Impact:** Data or action. The accessed system held customers' prompts and responses, and test keys that a researcher had placed in prompts were later used without authorization. [Source](https://www.gmicloud.ai/en/blog/security-incident-affecting-gmi-cloud-endpoints-on-openrouter): Bold heading 'What you should do', following paragraph, second and third sentences.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report (provider) — GMI Cloud, Security incident affecting GMI Cloud endpoints on OpenRouter (2026-11-24)](https://www.gmicloud.ai/en/blog/security-incident-affecting-gmi-cloud-endpoints-on-openrouter)
- [OpenRouter, Data Processing Incidents on Inference Providers (11/22/2026; actions taken, live list of provider security announcements) — router on the request path](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)
- [Dragos (HD Moore), Three breaches, endless leaks: Your AI supply chain needs canaries (2026-11-19; updated 2026-11-20) — researcher study; names none of the providers its findings concern and is cited here for context only](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
