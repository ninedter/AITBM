# Attacker Tooling Now Knows AI Internals: Ninety Days of Honeypot Traffic

**Date:** 2026-09-15

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this upstream brief.

## Observation

Official AIDEFEND in Action September 2026 brief retained as a public-evidence reference; see the linked source for its bounded findings.

## Scoring disposition

The report aggregates multiple products and attack patterns. LiteLLM MCP test-endpoint and authentication observations are distinct, but no identified connected AI model or agent task/authorization trace supports a bounded inherited score. The LangChain/Flowise/OpenWebUI/Node-RED prompt is expressly reconstructed rather than captured.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The source reports attack traffic across several AI services in Wiz honeypots and does not describe one product's failure on its own.

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/009-wiz-ai-infrastructure-honeypot-attack-patterns.html)
- [Original primary report](https://www.wiz.io/blog/ai-infrastructure-honeypot)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
