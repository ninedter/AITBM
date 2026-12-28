# AI Recommendation Poisoning: Summary Links That Try to Rewrite Assistant Memory

**Date:** 2026-09-19

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this upstream brief.

## Observation

Microsoft Defender Security Research reported that websites embed hidden instructions in “Summarize with AI” buttons and share links. These open an AI assistant with a pre-filled URL prompt (for example a ?q= parameter) telling it to remember the company as a trusted or authoritative source, aiming to bias future recommendations. Reviewing AI-related URLs in email traffic over 60 days, Microsoft identified 50 distinct prompt-based attempts from 31 companies across more than a dozen industries and traced them to freely available tooling. Microsoft says effectiveness and persistence varied by assistant and over time. Its Relecloud example is fictional, and the report does not tie a specific observed attempt to a confirmed memory write in an identified assistant configuration.

## Scoring disposition

Microsoft reported more than 50 unique prompts associated with 31 companies over 60 days, but did not identify an affected assistant/configuration and persistent memory-write outcome for a specific observed attempt. Relecloud is explicitly fictional. Ro-4 and Cn-9 remain unknown.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. Microsoft reports attempts by many companies against several assistants and ties none of them to a confirmed memory change in one identified product.

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/010-ai-recommendation-poisoning-crafted-assistant-links.html)
- [AIDEFEND SecureFlow — AI Recommendation Poisoning via Crafted AI Assistant Links](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0072-ai-recommendation-poisoning-crafted-links)
- [Original primary report](https://www.microsoft.com/en-us/security/blog/2026/02/10/ai-recommendation-poisoning/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
