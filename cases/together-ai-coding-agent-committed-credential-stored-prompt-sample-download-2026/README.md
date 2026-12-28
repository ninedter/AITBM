# Together AI security event: an AI coding agent committed a credential to a public repository, and an unauthorized party downloaded stored customer prompt samples

**Date:** 2026-11-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Together AI's handling of prompt samples taken from its serverless inference service (requests to the MiniMax M3, GLM-5.2 and Kimi K2.6 models, primarily on June 24, July 4, July 8 and July 14, 2026) and stored in a private Hugging Face repository for routine software testing, and the development workflow for Together AI's public GitHub repository xorl, in which an AI coding agent committed a credential that gave access to that private repository. The coding agent product and model, the commit date and the length of the exposure window are not stated.

**Outside boundary:** Together AI's other serverless inference traffic (it reports no evidence of prompt leakage beyond this incident), services reached with credentials found in the samples, the Hugging Face platform and GitHub are not assessed. The five Dragos canary credentials identify the researcher's test material only. Dragos's study (2026-11-19) does not name Together AI, and whether Together AI is one of the providers that study describes is not stated by either source and is not asserted here. AIDEFEND SecureFlow SF-0104 and AIDEFEND in Action AIA-0154 are discovery references.

## Observation

Together AI's notice (November 21, 2026, by its CEO) states that as part of routine software testing it collected prompt samples authorized for that use from requests to the MiniMax M3, GLM-5.2 and Kimi K2.6 models, primarily on June 24, July 4, July 8 and July 14, 2026, and stored them in a private Hugging Face repository. During development of its public GitHub repository xorl, an AI coding agent committed a credential that gave access to that repository; Together AI's automated scanning detected the exposed credential and the commit was reverted. During the exposure window an unauthorized party obtained the credential, downloaded the stored samples, searched them for credentials to other services and tested whether those were valid; five of the credentials tested were canary credentials from a Dragos security experiment. Together AI worked with an external forensic firm and law enforcement, reports no evidence of additional prompt leakage, and is still reviewing the samples' contents. It lists changes including scoped or short-lived credentials, credential checks on all pull requests, zero data retention as the default for new accounts and updated processes for the use of AI coding agents.

### Observed or reported sequence

1. Together AI collected prompt samples from serverless inference requests to MiniMax M3, GLM-5.2 and Kimi K2.6, primarily on June 24, July 4, July 8 and July 14, 2026, and stored them in a private Hugging Face repository for software testing (What happened, first paragraph).
2. During development of the public GitHub repository xorl, an AI coding agent committed a credential that gave access to the private Hugging Face repository; automated scanning detected it and the commit was reverted (What happened, second paragraph).
3. During the exposure window an unauthorized party obtained the credential, downloaded the samples, searched them for credentials to other services and tested them; five tested credentials were Dragos canary credentials (What happened, third paragraph).

### Controls reported as holding

- Together AI's automated scanning detected the exposed credential and the commit was reverted; the party still obtained the credential during the exposure window, whose length is not stated, so detection did not prevent the download.
- Together AI reports no evidence of prompt leakage beyond this incident after its review with an external forensic firm; this is a scope statement, not a measured control outcome.
- The changes listed (scoped or short-lived credentials, credential checks on all pull requests, zero data retention by default for new accounts, updated rules for AI coding agents) followed the incident and are not held controls.

## Related records

- Related record: [dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026](../dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026/README.md)
- Related record: [phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026](../phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026/README.md)
- Related record: [gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026](../gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026/README.md)
- Related record: [minimax-security-monitoring-forwarded-request-url-access-zdr-2026](../minimax-security-monitoring-forwarded-request-url-access-zdr-2026/README.md)
- Related record: [apiiro-claude-code-dont-ask-again-approvals-secrets-in-public-repositories](../apiiro-claude-code-dont-ask-again-approvals-secrets-in-public-repositories/README.md)

## Scoring disposition

Pr-3 and Cn-1 remain unscored. Evidence classification: Confirmed incident. Together AI confirms the event in its own notice, so the incident evidence class that Pr-3 and Cn-1 admit is available for the provider boundary, and AIDEFEND SecureFlow flow SF-0104 covers the same event from the same notice without adding observations. The notice establishes that prompt samples from serverless inference requests were kept in a private Hugging Face repository for software testing and that an AI coding agent committed a credential that gave access to that repository during development of the public xorl repository, but it does not complete one anchor. It describes the samples as authorized for testing use and states no retention period or minimization rule, so the Pr-3 clause that retained fields were unnecessary is not established; and it does not name the coding agent or describe its permissions or how the credential reached the commit, so no Cn-1 scope clause can be verified. No exact MITRE ATLAS case for this event was identified in v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-28); this is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6 (range 5.6–7.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** Not stated. Together AI says an AI coding agent committed a credential to its public repository and that its scanning detected it afterwards; the notice names no check that should have stopped the commit beforehand. [Source](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026): Sections 'What happened' (third paragraph) and 'Changes we have made'
- **Reach:** Anyone. The credential was committed to a public GitHub repository, and an unauthorized party obtained it while it was exposed. [Source](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026): Section 'What happened', third paragraph.
- **Impact:** Data or action. An unauthorized party downloaded stored prompts that customers had sent to Together AI's serverless inference service, searched them for credentials to other services and tested those credentials. [Source](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026): Section 'What happened', third paragraph.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report (provider) — Together AI (Vipul Ved Prakash), Security event: Prompt leakage for requests in June and July of 2026 (published 2026-11-21)](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026)
- [OpenRouter, Data Processing Incidents on Inference Providers (11/22/2026; actions taken, live list of provider security announcements) — a router that lists Together AI's notice](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)
- [Dragos (HD Moore), Three breaches, endless leaks: Your AI supply chain needs canaries (2026-11-19; updated 2026-11-20) — researcher study; names none of the providers its findings concern and is cited here for context only](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens)
- [AIDEFEND SecureFlow SF-0104 metadata — Together AI Prompt Leak: A Coding Agent Committed a Credential, Then Customer Prompt Samples Were Downloaded (the SecureFlow catalog, flows/catalog.json, lists it as updated 2026-11-24; cites the Together AI notice) — discovery reference](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0104-together-ai-coding-agent-credential-prompt-leak/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0154 (2026-11-24) — discovery reference](https://aidefendlabs.com/en/aia/aidefend-aia0154/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
