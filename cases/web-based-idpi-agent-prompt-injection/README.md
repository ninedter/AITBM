# Web-Based IDPI in the Wild: When Webpages Become Agent Prompt Delivery

**Date:** 2026-04-25

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unit 42 found malicious webpage instructions targeting browsing/ad-review agents and expressly did not confirm its depicted ad-review success.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Unit 42 reports malicious webpage instructions aimed at AI browsing and ad-review agents, while expressly stating it was unaware of confirmed real-world success against deployed ad-checking agents.

## Scoring disposition

Threat context by design: no ERS is produced where the victim AI boundary cannot be identified. Unit 42 reports in-the-wild telemetry of webpages carrying injected instructions aimed at unnamed AI browsing and ad-review agents, and states it is not aware of any confirmed real-world instance where such an attack succeeded against deployed ad-checking agents. No victim AI system, configuration or control outcome is identified, so the system and boundary steps of the scorability admission test fail.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The report describes malicious webpages aimed at AI agents in general and confirms no success against any named product.

## Sources

- [AIDEFEND in Action brief: Web-Based IDPI in the Wild: When Webpages Become Agent Prompt Delivery (2026-04-25)](https://aidefendlabs.com/en/aia/2026-04/014-web-based-idpi-agent-prompt-injection.html)
- [Unit 42, Palo Alto Networks (Beliz Kaleli, Shehroze Farooqi, Oleksii Starov, Nabeel Mohamed), Fooling AI Agents: Web-Based Indirect Prompt Injection Observed in the Wild (2026-03-03)](https://unit42.paloaltonetworks.com/ai-agent-prompt-injection/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
