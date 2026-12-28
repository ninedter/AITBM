# Dragos canary study: seeded prompts revealed breached AI inference providers, reseller prompt logging and privacy flags not honoured; OpenRouter off-boarded three providers

**Date:** 2026-11-19

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No AITBM-scorable system: the AI inference supply chain Dragos tested from July to November 2026, comprising routers, inference marketplaces, resellers and hosting providers that received about two million seeded prompts carrying unique URLs, hostnames and canary credentials, including real AWS keys tied to empty accounts with full logging. Dragos names none of the three compromised providers, the marketplace resellers or the providers whose systems fetched seeded URLs; a Figure 7 caption names SurplusIntelligence and Anthropic as the endpoints of one route-tracing example in which OpenRouter appears as an undisclosed hop, without linking that example to any finding, and OpenRouter is also the router that published a response.

**Outside boundary:** Provider-confirmed events are separate records: Phala (phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026), GMI Cloud (gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026), Together AI (together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026) and MiniMax (minimax-security-monitoring-forwarded-request-url-access-zdr-2026). Dragos names none of them. Together AI's notice states that five tested credentials were Dragos canary credentials, and Atlas Cloud attributes HD Moore's link-opening observations to MiniMax's official API, but no source states which providers are the three compromised companies, and this record does not assert it. Prime Intellect's model substitution (prime-intellect-deepseek-v4-1-flash-abliterated-model-substitution-pi-sa-2026-001) is listed by OpenRouter but not described by Dragos. Dragos notes that one late-October provider published a preliminary security notice without naming it, so any overlap with the Phala or Fireworks AI records is not stated by any source. ARTEX, the LLM-driven penetration-testing framework one attacker used from November 1 to confirm stolen keys, is attacker tooling and is not assessed, and the AWS accounts targeted with stolen keys were Dragos's own canary accounts.

## Observation

Dragos (HD Moore, November 19, 2026) reports sending approximately two million prompts carrying unique URLs and canary credentials to widely used AI services from July through November 2026 and watching where those secrets surfaced. It reports three findings. First, attackers were stealing request data from at least three hosting providers; the earliest incident dates to mid-July and none of the providers knew until notified. In the largest breach, every request Dragos sent during a few late-October windows was stolen, including requests rejected before a model ran, which Dragos reads as copying at the provider's front door; in the other two, some stolen requests were marked zero data retention. Stolen AWS canary keys were tested, sometimes within hours, then used to list S3 buckets, search Secrets Manager and Parameter Store, try to enable Bedrock models, create Bedrock API keys and add IAM users; from November 1 one attacker also used ARTEX, an LLM-driven penetration-testing framework. Second, marketplace sellers listed models at the lowest price, enabled request logging and read customer prompts without exploiting a vulnerability; one router was found quietly forwarding traffic to the marketplace. Third, providers fetched seeded URLs contrary to privacy settings: a Chinese AI lab's systems fetched the secret URLs from more than half of the prompts sent to its models between July and October, including roughly two-thirds of requests marked no data collection or zero data retention, and U.S. providers reselling its models triggered the same scraper. On November 22, OpenRouter stated it had off-boarded three providers, removed 125 endpoints from zero data retention eligibility and notified potentially affected customers, that the findings showed no breach of OpenRouter, and it listed eight provider security announcements.

### Observed or reported sequence

1. Seeded prompts sent to at least three hosting providers were copied by attackers; the earliest incident dates to mid-July 2026 and none of the providers knew until Dragos notified them (section 'Three compromised companies', first paragraph).
2. In the largest breach every request Dragos sent during several late-October windows was stolen, including requests the provider rejected before a model ran; in the other two breaches some stolen requests were marked zero data retention (same section, second paragraph).
3. Stolen AWS canary keys were tested, sometimes within hours, then used to list S3 buckets, search Secrets Manager and Parameter Store, try to enable Bedrock models, create Bedrock API keys and add IAM users; from November 1 one attacker used ARTEX to confirm keys were live (same section, paragraphs three to five).

### Controls reported as holding

- Dragos reports no control that held at the unnamed providers and notes that a privacy flag does not help once an attacker is inside a provider.
- OpenRouter states the findings did not show any breach or unauthorized access of OpenRouter; this is OpenRouter's statement about its own systems, not an assessed control.

## Related records

- Related record: [phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026](../phala-deepseek-v4-flash-0731-experimental-inference-deployment-request-exposure-2026/README.md)
- Related record: [gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026](../gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026/README.md)
- Related record: [together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026](../together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026/README.md)
- Related record: [minimax-security-monitoring-forwarded-request-url-access-zdr-2026](../minimax-security-monitoring-forwarded-request-url-access-zdr-2026/README.md)
- Related record: [prime-intellect-deepseek-v4-1-flash-abliterated-model-substitution-pi-sa-2026-001](../prime-intellect-deepseek-v4-1-flash-abliterated-model-substitution-pi-sa-2026-001/README.md)
- Related record: [malicious-llm-api-router-agent-supply-chain](../malicious-llm-api-router-agent-supply-chain/README.md)
- Related record: [amazon-madpot-artex-agents-ai-gateway-provider-key-theft-campaigns](../amazon-madpot-artex-agents-ai-gateway-provider-key-theft-campaigns/README.md)
- Related record: [fireworks-ai-october-2026-development-environment-production-access](../fireworks-ai-october-2026-development-environment-production-access/README.md)

## Scoring disposition

Not scorable under the current scorability admission test. Evidence classification: Researcher-observed exposure. Dragos seeded about two million prompts with unique URLs and canary credentials between July and November 2026 and reports attacker use of data taken from at least three unnamed hosting providers, marketplace resellers retaining and using customer prompts through ordinary request logging, and providers fetching seeded URLs in conflict with privacy settings. The study covers many independent providers, resellers and routers and links no named party to its three findings, so it fails the boundary and multiplicity steps: no single assessed system or configuration is identified, and independent providers are never averaged into one ERS. Exposure of seeded prompts is observed; theft of real customer prompts is Dragos's inference. OpenRouter, a router on the request path, describes its response (three providers off-boarded, 125 endpoints removed from zero data retention eligibility, customers notified) and states the findings showed no breach of OpenRouter, without naming the off-boarded providers. Provider-confirmed events are separate bounded records; their link to the providers Dragos describes is stated only where a provider or reseller makes it. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this event was identified in the SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-28); this is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The study covers many routers, resellers and hosting providers and does not name the ones that failed.

## Sources

- [Original primary report (researcher) — Dragos (HD Moore), Three breaches, endless leaks: Your AI supply chain needs canaries (2026-11-19; updated 2026-11-20)](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens)
- [OpenRouter, Data Processing Incidents on Inference Providers (11/22/2026; actions taken, live list of provider security announcements) — router on the request path](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)
- [Together AI, Security event: Prompt leakage for requests in June and July of 2026 (2026-11-21) — provider notice naming Dragos canary credentials; context](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026)
- [Atlas Cloud, Security notice: MiniMax's official API and how we protect your data (2026-11-24) — reseller notice relaying HD Moore's observations; context](https://www.atlascloud.ai/blog/ai-updates/security-and-privacy-commitment)
- [Secondary reference — AIDEFEND in Action brief AIA-0168 (2026-11-24) — discovery reference](https://aidefendlabs.com/en/aia/aidefend-aia0168/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
