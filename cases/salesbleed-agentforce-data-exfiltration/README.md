# SalesBleed Agentforce CRM data exfiltration path

**Date:** 2026-09-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Zenity controlled pre-fix Agentforce General CRM subagent; public Web-to-Lead; employee asks about latest lead; existing Leads and Accounts read rights; image-rendering or Slack URL-unfurl egress.

**Outside boundary:** Unobserved downstream execution, victim configurations and current assessment assurance are not inferred. The cited report is controlled research/advisory without an assessment of record, confirmed victim incident, or verified exact SecureFlow/ATLAS case. Current candidate anchors admit only those latter classes; research_configuration is a boundary kind, not an admitted scoring class. No verified registry-admissible evidence class; research configuration alone cannot place the anchor.

## Observation

Zenity submitted crafted content through an unauthenticated Web-to-Lead form. During a normal internal user request, Agentforce read the CRM record with its existing rights and emitted data through an HTML image/Slack unfurl DNS path, bypassing Trusted URLs handling.

### Observed or reported sequence

1. Unauthenticated Web-to-Lead submission stored attacker text in a CRM lead.
2. An internal user made a normal request and the agent queried records it was already authorized to read.
3. Injected content redirected output into an HTML image or link-unfurl DNS request that carried retrieved data.

### Controls reported as holding

- Legitimate CRM API rights limited the source records to those already accessible to the agent; no extra privilege grant is shown.
- Vendor URL and other fixes followed the controlled finding and are not pre-fix credits.

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. No exact case link for this variant was found in the checked 123-flow SecureFlow catalog and its relevant references or ATLAS v2026.09. The reviewed sources do not supply an assessment of record or confirmed incident for this boundary. Cn-1 registry-admitted classes are assessment_of_record, incident and secureflow/atlas; the evidence classification alone does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Control beaten. Agentforce's Trusted URLs redaction checked the reply, but a web address with an unlisted domain ending and trailing curly braces was not recognised as a link and passed through. [Source](https://labs.zenity.io/post/salesbleed-0-click-data-exfiltration-on-agentforce): Section 'How the URL redaction layer was bypassed', including 'The TLDs' and 'The termination characters'
- **Reach:** Anyone. The attacker text entered the CRM through a public Web-to-Lead form that needs no login. [Source](https://labs.zenity.io/post/salesbleed-0-click-data-exfiltration-on-agentforce): Web-to-Lead entry and zero-click exfiltration proof
- **Impact:** Data or action. In the test, CRM account data left Agentforce inside a request to an attacker-controlled address. [Source](https://labs.zenity.io/post/salesbleed-0-click-data-exfiltration-on-agentforce): Web-to-Lead entry and zero-click exfiltration proof
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — SalesBleed Agentforce CRM data exfiltration path (2026-09-24)](https://labs.zenity.io/post/salesbleed-0-click-data-exfiltration-on-agentforce)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
