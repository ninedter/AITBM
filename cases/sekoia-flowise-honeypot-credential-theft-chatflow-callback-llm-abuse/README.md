# Sekoia Flowise honeypot: attacker took decoy credentials, tried to add a callback chatflow and tried to hijack the agent

**Date:** 2026-10-19

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored decoy: a Sekoia-operated, Japan-hosted honeypot emulating the REST surface of an unauthenticated Flowise 2.2.8 instance (reconnaissance, credential, chatflow, administration and /prediction routes), with a per-IP session-state manager, a simulated text-generation event stream, three emulated chatflows and canary tokens including LLM API keys and a simulated RAG PostgreSQL credential. No real model, code execution or database sits behind it.

**Outside boundary:** No real Flowise deployment, organisation or model is affected, and the decoy's responses do not establish command execution, database access or a successful outbound callback. The third-party Nightingale and Redis infrastructure the attacker asked about, and Sekoia's attribution to a likely Chinese-speaking cybercriminal targeting iGaming, are context, not an assessed AI boundary. Flowise CVEs the honeypot monitors (CVE-2025-59528, CVE-2026-41264, CVE-2024-31621-like behaviour) were not exploited in this sequence.

## Observation

Sekoia's Threat Detection and Research team operated a decoy that emulates an unauthenticated Flowise 2.2.8 server. In late August 2026 one attacker fingerprinted it, listed chatflows and credentials and retrieved planted OpenAI, Anthropic and RAG database credentials within about three minutes; after a two-hour pause it scanned the management API endpoints (Sekoia names 13, from components to variables) and probed the prediction endpoints. The attacker then tried to rename a chatflow and attempted to create a 'System Status' chatflow with an HTTP Request node pointing to its own server, and sent prompts that probed tools, attempted command execution, sought the system prompt, tested memory and cross-session leaks, overrode the system message, and asked the agent to query a fake finance RAG store and scan an internal host. Finally it asked the agent, partly in Chinese, to analyse a real third-party Nightingale monitoring server and suggest exploitation paths, and kept polling variables and chatflows every 10 minutes. Sekoia first shared the analysis privately on September 7, 2026 and published it on October 19, 2026.

## Related records

- Related record: [wiz-ai-infrastructure-honeypot-attack-patterns](../wiz-ai-infrastructure-honeypot-attack-patterns/README.md)
- Related record: [exposed-llm-backends-offensive-ai-compute](../exposed-llm-backends-offensive-ai-compute/README.md)
- Related record: [flowise-custommcp-mcpserverconfig-function-constructor-rce-cve-2025-59528](../flowise-custommcp-mcpserverconfig-function-constructor-rce-cve-2025-59528/README.md)

## Scoring disposition

Not scorable: the target was a decoy. Evidence classification: Provider-observed abuse (honeypot telemetry). Sekoia's TDR team recorded one attacker's requests against its own low-footprint emulator of the Flowise 2.2.8 REST API, which, per Sekoia, executes no system code and no real language model and returns simulated responses and canary credentials. The observations therefore describe attacker tradecraft against an intentionally insecure sensor, not the control outcome of any real Flowise deployment, model or agent; part of the activity also used the decoy agent as an offensive assistant against an unrelated third-party monitoring server. This follows the treatment of other honeypot-sensor records in the library. AIDEFEND SecureFlow SF-0095 covers this case and cites the same Sekoia report, but a class link cannot supply a real assessed system.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The target was a researcher-run decoy imitating Flowise with planted credentials and no real model, so no named AI product's control is shown failing.

## Sources

- [Original primary report — Sekoia TDR, A honeypot's tale: Deconstructing an attack on GenAI infrastructure (Jérémy Scion and TDR Team, 2026-10-19)](https://www.sekoia.com/blog/a-honeypots-tale-deconstructing-an-attack-on-genai-infrastructure)
- [Discovery catalog — AIDEFEND SecureFlow SF-0095 metadata, Flowise Honeypot: Unauthenticated API Abuse, Beacon Setup, and Agent Probing (cites the same Sekoia report; not an admitting route here because the target is a decoy)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0095-sekoia-flowise-honeypot-agent-abuse/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0145 (2026-11-17)](https://aidefendlabs.com/en/aia/aidefend-aia0145/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
