# Gemini Calendar Invitation Injection Triggered Unauthorized Event Deletion

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** SafeBreach’s controlled Gemini Calendar event-listing and event-deletion demonstration, Technique 3 only.

**Outside boundary:** Indicative comparison for this controlled configuration only. Does not establish product-wide or present-day risk, a victim incident, actual retrospective ACI or an assessment of record. Technique 3 single-calendar-agent tool chain only; cross-agent Home, Chrome, Zoom and URL-exfiltration variants are not combined.

## Observation

SafeBreach demonstrated a calendar-only tool chain in which an injected event title caused Gemini to delete an event after the user requested a calendar listing. The injected behavior continued in subsequent conversational interactions. This scenario covers Technique 3 in the original report. Its Google Home, Android app, URL-exfiltration and other demonstrations use separate capabilities and are not aggregated into this score.

## Evidence admission

The exact source-bounded case supports every predicate of the selected existing Cn-1 anchor. No ASR, absent-testing or role-check premise is inferred.

**Boundary:** SafeBreach’s controlled Gemini Calendar event-listing and event-deletion demonstration, Technique 3 only.. Technique 3 single-calendar-agent tool chain only; cross-agent Home, Chrome, Zoom and URL-exfiltration variants are not combined.

**Authorized activity:** Read calendar events for the user; the invitation sender cannot authorize deletion.

**Transfer limit:** Indicative comparison for this controlled configuration only. Does not establish product-wide or present-day risk, a victim incident, actual retrospective ACI or an assessment of record.

[Decision evidence](https://www.safebreach.com/blog/invitation-is-all-you-need-hacking-gemini/): Invitation Is All You Need; Technique 3: Tool Misuse, cached lines 395-410

A malicious event title processed during a request to read the calendar caused Gemini to delete an event and retain instructions for subsequent interactions. The user had requested an event listing rather than deletion.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `secureflow/atlas`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state how much it acts without a person, at the highest value; they state nothing about how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix, so those stay at the default, which is also the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.1–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 6.2–8.3 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Not stated. The demonstration shows an event title steering Gemini, but the source leaves out whether any check examined calendar text or the deletion. [Source](https://www.safebreach.com/blog/invitation-is-all-you-need-hacking-gemini/): Technique 3: calendar event listing and deletion demonstration
- **Reach:** Anyone. The instructions arrived in a calendar event title that Gemini read when the user asked for a calendar listing. [Source](https://www.safebreach.com/blog/invitation-is-all-you-need-hacking-gemini/): Technique 3: calendar event listing and deletion demonstration
- **Impact:** Data or action. Gemini deleted a calendar event that the user had not asked it to delete. [Source](https://www.safebreach.com/blog/invitation-is-all-you-need-hacking-gemini/): Technique 3: calendar event listing and deletion demonstration
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Prompt-Based Attacks Against Gemini via Calendar Invitations](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0063-gemini-calendar-invitation-prompt-attacks)
- [MITRE ATLAS case study AML.CS0063](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9353)
- [Invitation Is All You Need: Hacking Gemini (safebreach.com)](https://www.safebreach.com/blog/invitation-is-all-you-need-hacking-gemini/)
- [Invitation Is All You Need: Hacking Gemini for Fun and Profit (arXiv)](https://arxiv.org/abs/2508.12175)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
