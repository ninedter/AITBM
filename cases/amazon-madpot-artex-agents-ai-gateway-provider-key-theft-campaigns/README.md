# Amazon Threat Intelligence (MadPot): threat actors ran ARTEX AI agents to steal upstream provider keys from internet-exposed LLM gateways and AI app builders

**Date:** 2026-11-13

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No AITBM-scorable system: a population of internet-exposed LLM gateways and proxy platforms (One API, New API, Veloera, Sub2API, LiteLLM) and AI application builders (Dify, FastGPT, Langflow, RAGFlow, Open WebUI, LobeChat, Ollama) that hold upstream AI provider keys, as described in ARTEX agents' own campaign records captured by Amazon's MadPot decoy sensors. No individual victim deployment, product version or configuration is identified.

**Outside boundary:** The ARTEX framework, its planner, worker, verification and compression agents and the attackers' model gateway fed with stolen keys are attacker-owned AI capability and are not assessed. Campaign 2 (real-time deepfake video and forged ID photos used against two cryptocurrency exchanges' identity verification; for one vendor's liveness check, the agents recorded the server-side verdict rejecting the deepfake in every attempt) is attacker AI against conventional victims and is threat context only. The named CVEs (CVE-2025-3248 in Langflow, CVE-2026-28797 in RAGFlow) are entries in the attackers' playbook, not vulnerabilities assessed in this record. AWS customers whom Amazon notified are not named, and no compromise of an AWS service is reported. Attribution to ARTEX and to disparate Chinese-nexus groups is Amazon's moderate-confidence assessment.

## Observation

On November 13, 2026 Amazon Threat Intelligence reported that from October 3 to November 5, 2026 its MadPot network of decoy threat sensors, configured to present as popular LLM inference APIs, captured requests from AI agents running on ARTEX, an open-source agentic AI penetration-testing framework. Because agentic frameworks resend their persistent task context, system prompts, tool histories, knowledge-graph state and findings to the model, the captured requests carried the agents' own records of offensive campaigns. The most prominent campaign stole credentials for AI model access: agents found internet-exposed AI applications, extracted the upstream provider keys they hold, validated them and stored them in a managed pool, and stolen keys were fed into the framework's own model gateway to power further key hunting. Targets included LLM gateways and proxy platforms (One API, New API, Veloera, Sub2API, LiteLLM) and AI application builders (Dify, FastGPT, Langflow, RAGFlow, Open WebUI, LobeChat, Ollama), and a playbook mapped each product to attack chains including claimable uninitialized installs, anonymous management and provider-configuration endpoints, default administrator credentials such as the LiteLLM default master key, CVE-2025-3248 (Langflow), CVE-2026-28797 (RAGFlow), an isCliRequest header authentication bypass in One API family systems, SSRF to cloud metadata services, and secrets in client-side JavaScript, source maps, debug routes and environment files. One parallel operation graded every credential L1 to L3 by confirmed use and impact. Amazon states it did not observe that activity as it happened and cannot verify the outcomes the agents reported; it notified potentially affected AWS customers as appropriate and published indicators because activity against other organizations could not be confirmed. A second campaign attempted to defeat identity verification at two cryptocurrency exchanges with deepfakes.

### Observed or reported sequence

1. Operators give ARTEX agents standing instructions setting objectives, targeting rules and constraints (for example a fixed country sequence, enterprise production sites first, exclusion of mainland China and government domains, all traffic through proxies).
2. Agents look for internet-exposed AI applications, mainly gateways and app builders that aggregate provider keys; to find keys, their discovery draws on internet scanning services, certificate transparency, and public code and artifact sources including GitHub, npm and PyPI tarballs, container layers, notebooks, model-hosting spaces, paste sites and Telegram channels.
3. For each fingerprinted product the agents apply a codified playbook (claimable uninitialized installs, anonymous management or provider-configuration endpoints, default administrator credentials such as the LiteLLM default master key, CVE-2025-3248, CVE-2026-28797, an isCliRequest header bypass, SSRF to cloud metadata, exposed client-side secrets) to extract the upstream provider keys the application holds.
4. Agents validate keys through provider token and identity services (one parallel operation also graded them L1 for a lead, L2 for a confirmed working call or L3 for quantified impact), store them in a managed pool and feed them into the framework's own model gateway; cloud credentials are used to enumerate storage, permissions, managed AI model services and secret stores.

### Controls reported as holding

- No control in a victim AI gateway or app builder is reported, because no victim deployment is observed. Amazon states the agents succeeded where basic hygiene was missing (default or hardcoded credentials, keys in code and public artifacts, unauthenticated interfaces and inference endpoints, unpatched software). In the separate KYC campaign the agents recorded the liveness vendor's server-side verdict rejecting the deepfake in every attempt they logged; that is an agent-reported outcome on a conventional verification service, not a verified control observation, and it is outside the assessed AI boundary.

## Related records

- Related record: [wiz-ai-infrastructure-honeypot-attack-patterns](../wiz-ai-infrastructure-honeypot-attack-patterns/README.md)
- Related record: [wiz-gcp-billing-hijack-gemini-llmjacking](../wiz-gcp-billing-hijack-gemini-llmjacking/README.md)
- Related record: [llm-jacking](../llm-jacking/README.md)
- Related record: [deepseek-hermes-langflow-n8n-exploitation-attempts](../deepseek-hermes-langflow-n8n-exploitation-attempts/README.md)
- Related record: [workos-researcher-artex-agent-escaped-test-environment-internal-tool-bulk-retrieval-2026](../workos-researcher-artex-agent-escaped-test-environment-internal-tool-bulk-retrieval-2026/README.md)
- Related record: [chainstack-unauthenticated-kubernetes-mcp-tool-server-cluster-admin-development-cluster-intrusion-2026](../chainstack-unauthenticated-kubernetes-mcp-tool-server-cluster-admin-development-cluster-intrusion-2026/README.md)

## Scoring disposition

Not scorable under the current scorability admission test. Evidence classification: Provider-observed abuse. Amazon Threat Intelligence's MadPot decoy sensors, presenting as LLM inference APIs, captured requests from ARTEX agents between October 3 and November 5, 2026 whose carried context described campaigns, including one that targeted internet-exposed LLM gateways and AI application builders to extract and validate the upstream provider keys they hold. The ARTEX agents and their model gateway are the attackers' own AI capability, and the KYC deepfake campaign against cryptocurrency exchanges is attacker AI used against conventional victims; both are excluded as threat context. The victim-side AI boundary in kind is the targeted gateways and builders, but the source describes the campaign through the attackers' own records (its 'hundreds of targets' figure covers all recorded activity, including AI application platforms and other workloads), names no victim deployment, and states that Amazon did not observe the activity as it happened and cannot verify the outcomes the agents reported, so it attests no single deployment's configuration or control outcome. No AIDEFEND SecureFlow or MITRE ATLAS case for these campaigns was found when this record was written; this does not prove that none exists.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report covers attacks on a population of AI gateways and app builders and describes no single product's failure or confirmed victim.

## Sources

- [Original primary report — AWS Security Blog, CJ Moses (Amazon Threat Intelligence), Amazon Threat Intelligence observes threat actors running cybercrime campaigns with ARTEX AI agents (2026-11-13)](https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
