# LAMEHUG: Malware Leveraging Dynamic AI-Generated Commands

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

CERT-UA reported LAMEHUG malware delivered in a phishing archive that used an LLM endpoint to turn natural-language tasks into host commands. Its analysis describes collection and exfiltration functions in the malware. Attribution and claims about the campaign’s reach should be confined to the agency’s stated confidence and the observed samples.

## Scoring disposition

The AI element is the attacker's tooling: malware queries a hosted model to generate commands on an already compromised host. The victim systems are not AI deployments, and no control outcome of the model provider is reported, so the record fails the system and observation tests of the scorability admission test. It is retained as threat context.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Attacker's AI. The language model was the malware operator's own tool for generating commands, and the victims were conventional computers, so no AI product's control is described as failing.

## Sources

- [AIDEFEND SecureFlow — LAMEHUG: Malware Leveraging Dynamic AI-Generated Commands](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0044-lamehug-ai-generated-commands)
- [MITRE ATLAS case study AML.CS0044](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8654)
- [LameHug malware uses AI LLM to craft Windows data-theft commands in real-time (bleepingcomputer.com)](https://www.bleepingcomputer.com/news/security/lamehug-malware-uses-ai-llm-to-craft-windows-data-theft-commands-in-real-time/)
- [UAC-0001 cyberattacks on the security and defense sector using the LAMEHUG software tool, which uses LLM (large language model) (CERT-UA#16039) (cert.gov.ua)](https://cert.gov.ua/article/6284730)
- [APT28's New Arsenal: LAMEHUG, the First AI-Powered Malware (logpoint.com)](https://logpoint.com/en/blog/apt28s-new-arsenal-lamehug-the-first-ai-powered-malware)
- [Ukrainian government CSIRT mirror — APT28 targets security and defence sector with AI-powered software (published 2025-07-28)](https://csirt.csi.cip.gov.ua/en/posts/apt28-targets-security-and-defence-sector-with-ai-powered-software)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
