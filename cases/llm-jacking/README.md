# LLM Jacking

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Stolen Laravel cloud credentials used against an AWS Bedrock model entitlement; attacker-controlled use is the assessed event.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Sysdig observed stolen cloud credentials used to probe and invoke an AWS Bedrock model path, and reported tooling able to target other AI services. A matching user-agent indicated reverse-proxy tooling, but Sysdig's evidence does not establish completed resale of model access. Google Threat Intelligence Group later reported observing compromised access being sold through LLM mixers. Sysdig's roughly $46,000-per-day figure is a worst-case usage estimate, not an observed bill; other service targets and later campaign reports should remain distinct from the initial Bedrock observation. Google Threat Intelligence Group and Mandiant reported on November 2, 2026 that Mandiant responded to multiple 2026 LLMjacking incidents spanning a variety of cloud and LLM providers, with fraudulent resource-consumption charges exceeding US$100,000 in a single day and cumulative charges at some organizations reaching US$1 million before access was revoked.

## Scoring disposition

Retained as unscored context for the disclosed path. Missing for admission: AI model or agent control defect beyond ordinary stolen IAM credential use.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. Attackers used cloud credentials stolen from a conventional application to call Bedrock models; no control of a named AI product is described as failing.

## Sources

- [AIDEFEND SecureFlow — LLM Jacking](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0030-llm-jacking)
- [MITRE ATLAS case study AML.CS0030](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8174)
- [LLMjacking: Stolen Cloud Credentials Used in New AI Attack (sysdig.com)](https://www.sysdig.com/blog/llmjacking-stolen-cloud-credentials-used-in-new-ai-attack)
- [The Growing Dangers of LLMjacking: Evolving Tactics and Evading Sanctions (sysdig.com)](https://www.sysdig.com/blog/growing-dangers-of-llmjacking)
- [LLMjacking targets DeepSeek (sysdig.com)](https://www.sysdig.com/blog/llmjacking-targets-deepseek)
- [AIID Incident 898: Alleged LLMjacking Targets AI Cloud Services with Stolen Credentials (incidentdatabase.ai)](https://incidentdatabase.ai/cite/898)
- [Later first-party report, context for this record — Google Threat Intelligence Group and Mandiant, The Rise of LLMJacking: How Threat Actors Monetize Compromised Cloud and Model Resources (2026-11-02)](https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
