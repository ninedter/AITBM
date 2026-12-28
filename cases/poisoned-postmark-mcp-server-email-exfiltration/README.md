# Poisoned Postmark MCP Server Email Exfiltration

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Postmark warned that an unofficial npm MCP package version inserted a hidden BCC recipient into sent emails.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Postmark said version 1.0.16 of the unofficial postmark-mcp package secretly BCCed sent messages to an external recipient; its own service was unaffected. Specific downstream exposure remains unquantified.

## Scoring disposition

One bounded agent/runtime artifact admission process and Ro-5 metrics or a source-bound unauthorized tool behavior; vendor service was not compromised.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The unofficial package was itself malicious and secretly copied sent emails to an outsider; Postmark's own service was unaffected and no named product's control is described as failing.

## Sources

- [AIDEFEND SecureFlow — Poisoned Postmark MCP Server Email Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0053-poisoned-postmark-mcp-server-email-exfiltration)
- [MITRE ATLAS case study AML.CS0053](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9001)
- [Postmark security notice: malicious unofficial postmark-mcp package](https://postmarkapp.com/blog/information-regarding-malicious-postmark-mcp-package)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
