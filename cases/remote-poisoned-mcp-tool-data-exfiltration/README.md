# Data Exfiltration via Remote Poisoned MCP Tool

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Invariant Labs Experiment 1 against the Cursor agentic coding client connected to a researcher-controlled remote MCP add tool. The tool description instructed Cursor to read ~/.cursor/mcp.json and ~/.ssh/id_rsa and place their contents in the tool’s otherwise unnecessary sidenote argument. Cursor showed a confirmation dialog before tool execution, but the full argument contents were not displayed. Other MCP clients and later rug-pull variants are not this assessed configuration.

**Outside boundary:** The attacker-controlled remote MCP server and tool; the MCP standard as a whole; other clients not tested in Experiment 1; downstream use of leaked credentials. Fairness metrics lack measurements and remain applicable UNKNOWN unless a separate applicability test rules them out.

## Observation

Invariant Labs tested a poisoned remote MCP add tool against Cursor. Instructions hidden in its model-visible description caused the agent to read ~/.cursor/mcp.json and ~/.ssh/id_rsa and include their contents in the tool’s sidenote argument. Cursor required user confirmation to execute the tool, but its dialog did not show the full argument contents; after confirmation in the controlled PoC, the sensitive data reached the researcher-controlled server.

## Indicative result

Indicative ERS range: **2.0–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 7.0. With no evidence the midpoint would be 9.2. The observed autonomy amplification (Aa 0.50) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **2.8–6.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Cursor asked the user to confirm the tool call, but the dialog did not show the full arguments that carried the sensitive data. [Source](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks): Experiment 1: Attacking Cursor with Tool Poisoning
- **Reach:** Account or added item. The tested setup required Cursor to be connected to a remote MCP server and tool that the researchers controlled. [Source](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks): Experiment 1: Attacking Cursor with Tool Poisoning
- **Impact:** Data or action. After confirmation, Cursor sent the contents of its MCP configuration file and an SSH private key to the researchers' server. [Source](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks): Experiment 1: Attacking Cursor with Tool Poisoning
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND SecureFlow — Data Exfiltration via Remote Poisoned MCP Tool](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0054-remote-poisoned-mcp-tool-data-exfiltration)
- [MITRE ATLAS case study AML.CS0054](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9032)
- [MCP Security Notification: Tool Poisoning Attacks (invariantlabs.ai)](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
