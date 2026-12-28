# AI in the Middle: Web-Based AI Services as C2 Relays

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

Check Point Research tested web AI assistants as intermediaries for malware command traffic. In its proof of concept, a prompt caused the service to retrieve an attacker URL carrying victim data, and the service response carried attacker-supplied instructions back to the malware. The report demonstrates the relay mechanism; it does not establish deployment of this channel in an observed campaign.

## Scoring disposition

The compromised asset is a conventional endpoint running Check Point's proof-of-concept implant, and the Grok and Microsoft Copilot web interfaces served as relay channels. Check Point does report some provider-side restrictions: it could not send data to direct IPs or plain HTTP, and some services tried to block or sanitize obviously malicious or sensitive data. It also reports that encrypting or encoding the data as a high-entropy blob was enough to bypass those checks. These are partial observations of provider safeguards, not a bounded assessment of one assistant deployment's control outcome. The implant is out of scope, so the record fails the system and observation tests of the scorability admission test. It is retained as threat context for assessments of AI services that offer anonymous URL fetching.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Attacker's AI. The compromised asset is an ordinary computer running a test implant; the web AI services only relayed the attacker's commands, and no failure of their own controls is assessed.

## Sources

- [AIDEFEND SecureFlow — AI in the Middle: Web-Based AI Services as C2 Relays](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0061-ai-in-the-middle-web-ai-services-c2-relays)
- [MITRE ATLAS case study AML.CS0061](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9263)
- [AI in the Middle: Turning Web-Based AI Services into C2 Proxies & The Future Of AI Driven Attacks (research.checkpoint.com)](https://research.checkpoint.com/2026/ai-in-the-middle-turning-web-based-ai-services-into-c2-proxies-the-future-of-ai-driven-attacks/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
