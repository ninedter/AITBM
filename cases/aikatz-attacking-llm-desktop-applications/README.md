# AIKatz: Attacking LLM Desktop Applications

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred from this attack flow.

## Observation

Lumia researchers demonstrated that authentication tokens could be recovered from the memory of LLM desktop clients. A stolen token can let an attacker act through the victim account and affect conversation context. The report is a researcher demonstration of token extraction and of using the access to inject prompts into conversations; it documents no victim incident.

## Scoring disposition

MITRE ATLAS AML.CS0036 describes one attacker technique (scraping a session token from the process memory of a desktop LLM client after the attacker already has access to the victim's machine, then replaying it to the vendor backend) demonstrated on three independent vendor products with different client implementations, backends and downstream reach. The record gives no per-product evidence and generalises the key behaviour only to many applications, so it establishes neither one bounded system nor one representative configuration class. The record fails the boundary test and multiplicity rule of the scorability admission test.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report covers token extraction from three separate desktop clients as a group and describes no single product's failure on its own.

## Sources

- [AIDEFEND SecureFlow — AIKatz: Attacking LLM Desktop Applications](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0036-aikatz-attacking-llm-desktop-applications)
- [MITRE ATLAS case study AML.CS0036](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8389)
- [AIKatz - All Your Chats Are Belong To Us (lumia.security)](https://www.lumia.security/blog/aikatz)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
