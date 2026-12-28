# SesameOp: Novel backdoor uses OpenAI Assistants API for command and control

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

Microsoft DART investigated SesameOp on a compromised host and found that the backdoor used the OpenAI Assistants API as a covert command channel. The implant retrieved attacker instructions and returned encrypted results through that service. The public report describes a months-long intrusion in the investigated environment; it does not imply that OpenAI’s API itself was compromised.

## Scoring disposition

The compromised asset is a conventional Windows host; the hosted AI API serves only as a command-and-control channel, the provider disabled the actor-associated API key and account after notification, but no bounded OpenAI model or agent control outcome is reported. The record fails the system and observation tests of the scorability admission test and is retained as threat context.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Attacker's AI. The backdoor only used the OpenAI Assistants API as its command relay on a conventional compromised host, and no AI product's control is described as failing.

## Sources

- [AIDEFEND SecureFlow — SesameOp: Novel backdoor uses OpenAI Assistants API for command and control](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0042-sesameop-openai-assistants-api-c2)
- [MITRE ATLAS case study AML.CS0042](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8577)
- [SesameOp: Novel backdoor uses OpenAI Assistants API for command and control (microsoft.com)](https://www.microsoft.com/en-us/security/blog/2025/11/03/sesameop-novel-backdoor-uses-openai-assistants-api-for-command-and-control/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
