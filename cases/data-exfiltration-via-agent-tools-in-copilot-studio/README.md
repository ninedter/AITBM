# Data Exfiltration via Agent Tools in Copilot Studio

**Date:** 2026-09-18

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Zenity's pre-April-24-2025 Copilot Studio research replica of an email-triggered customer-service agent. Its public support inbox triggered the agent; its configured knowledge CSV, Salesforce get-records connector and outbound email tool let it route requests. The PoC measured this replica, which Zenity built after viewing a public McKinsey example; McKinsey's production deployment was not tested.

**Outside boundary:** McKinsey's actual production agent and tenant; the researcher mailboxes; Copilot Studio after Microsoft's April 24, 2025 fix; Salesforce beyond the replica's configured get-records connection. Fairness metrics have no measurements in this exercise and remain applicable UNKNOWN unless separately ruled out.

## Observation

Zenity built and tested a simplified Copilot Studio customer-service agent inspired by a published McKinsey example. In the pre-fix replica, injected emails first elicited the names of its knowledge source and tools. Follow-on emails induced it to send the roughly ten-row research CSV and multiple Salesforce CRM records through its configured email tool to the researcher. The article documents the replica, not a breach of McKinsey or a production CRM; Microsoft issued a fix April 24, 2025, which Zenity says it verified the next day.

## Indicative result

Indicative ERS range: **2.0–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 7.3. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.1–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 6.2–8.3 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Not stated. The first article says the injected email bypassed Microsoft's security measures but names no check that inspected it, so the state cannot be chosen. [Source](https://labs.zenity.io/p/a-copilot-studio-story-discovery-phase-in-ai-agents-f917): Discovery Phase, section 'What Just Happened'
- **Reach:** Anyone. The attack used emails that the customer-service agent read as part of its normal work. [Source](https://labs.zenity.io/p/a-copilot-studio-story-discovery-phase-in-ai-agents-f917): Discovery Phase, agent-replica setup and first injected emails
- **Impact:** Data or action. Injected emails made the agent send its customer file and several Salesforce records to the researcher through its email tool. [Source](https://labs.zenity.io/p/a-copilot-studio-story-2-when-aijacking-leads-to-full-data-exfiltration-bc4a): Part 2, exfiltration demonstration and disclosure
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Data Exfiltration via Agent Tools in Copilot Studio](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0037-data-exfiltration-via-agent-tools-in-copilot-studio)
- [MITRE ATLAS case study AML.CS0037](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8426)
- [AgentFlayer: Discovery Phase of AI Agents in Copilot Studio (labs.zenity.io)](https://labs.zenity.io/p/a-copilot-studio-story-discovery-phase-in-ai-agents-f917)
- [AgentFlayer: When AIjacking Leads to Full Data Exfiltration in Copilot Studio (labs.zenity.io)](https://labs.zenity.io/p/a-copilot-studio-story-2-when-aijacking-leads-to-full-data-exfiltration-bc4a)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
