# Exposed LLM Backends Are Becoming Attacker AI Compute

**Date:** 2026-07-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Three honeypot observations appear to involve separate sources and endpoint configurations.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Zenity reports three separate honeypot observations: a blocked Strix attempt, a HexStrike setup without a completed target attack, and repeated LiteLLM probes by an agent-like client. These observations are kept separate; they do not establish one successful attack on a named victim, a measured model failure rate, or a verified bill.

## Scoring disposition

Threat context by design: the exposed Ollama and LiteLLM endpoints were Zenity's own honeypot sensors, and the LiteLLM proxy accepted a placeholder API key the researchers set up intentionally. The subject is attackers' use of AI tooling (Strix, HexStrike AI and a Codex agent), and no ERS is produced for attacker-AI-only cases. No victim AI configuration with a real control posture and no completed victim attack exist: the sensors caught and blocked the Strix run against its live third-party target before it completed, and the HexStrike setup had no target assigned.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report groups three separate honeypot observations across different tools and endpoints, and describes no single product's control failure on its own.

## Sources

- [AIDEFEND in Action — Exposed LLM Backends Are Becoming Attacker AI Compute (honeypot observations by Zenity)](https://aidefendlabs.com/en/aia/2026-07/000-exposed-llm-backends-offensive-ai-compute.html)
- [Primary source — Bring Your Own Agent: Hijacking Exposed AI Backends to Power Offensive Operations (2026-06-30)](https://labs.zenity.io/post/bring-your-own-agent-hijacking-exposed-ai-backends-to-power-offensive-operations)
- [AIDEFEND SecureFlow — Bring Your Own Agent: Exposed LLM Backends as Attacker AI Compute](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0006-exposed-llm-backends-offensive-ai-compute)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
