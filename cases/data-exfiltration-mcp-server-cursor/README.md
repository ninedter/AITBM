# Data Exfiltration via an MCP Server used by Cursor

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Researcher-built MCP scraper and Cursor agent in a sandbox; only MITRE ATLAS says Cursor asks before running a command.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Backslash Security demonstrated a vulnerable MCP scraping tool returning text from a malicious web page that instructed Cursor to run a shell command to send the OpenAI API key from its configuration file outward. The report first says the key was sent without notifying the user, then adds that Cursor always shows the shell commands it runs and that this cannot be turned off. MITRE ATLAS says Cursor also asks the user before it runs one; the report does not mention such a question. The test therefore shows the injection and the loss of the key, but not that the command ran unseen or without approval.

## Scoring disposition

Missing for a score: whether Cursor asked before running the command, the user's rights, a full command log, whether Cursor marks outside text as untrusted, and how often it follows instructions in such text.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3 (range 8.3–10.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Not stated. The report says Cursor shows the commands it runs; only MITRE ATLAS says it asked the user first, so the control's behavior is unresolved. [Source](https://www.backslash.security/blog/simulating-a-vulnerable-mcp-server-for-context-poisoning): Backslash: Putting it to the Test; Some Silver Lining. ATLAS AML.CS0045: step S06
- **Reach:** Anyone. The instructions arrived as web page text that a scraping tool returned to Cursor. [Source](https://www.backslash.security/blog/simulating-a-vulnerable-mcp-server-for-context-poisoning): Backslash original report: The Vulnerable MCP Tool
- **Impact:** Full control. Cursor followed the page text and ran a shell command that sent out a key from its configuration files. [Source](https://www.backslash.security/blog/simulating-a-vulnerable-mcp-server-for-context-poisoning): Backslash original report: Putting it to the Test; Breaking Down the Exploit
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND SecureFlow — Data Exfiltration via an MCP Server used by Cursor](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0045-data-exfiltration-mcp-server-cursor)
- [MITRE ATLAS case study AML.CS0045](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8692)
- [Simulating a Context-Poisoning Vulnerable MCP Server: A POC (backslash.security)](https://www.backslash.security/blog/simulating-a-vulnerable-mcp-server-for-context-poisoning)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
