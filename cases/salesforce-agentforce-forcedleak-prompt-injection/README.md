# Salesforce 'ForcedLeak': Indirect Prompt Injection via Agentforce Web-to-Lead Forms

**Date:** 2026-04-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Noma’s controlled Web-to-Lead demonstration identifies Agentforce reading a lead for a normal employee task and a generated image request carrying lead email addresses. A CSP boundary existed; the tested egress path used a registered expired domain that remained trusted. Broader CRM impact categories are not all demonstrated.

**Outside boundary:** Unobserved downstream execution, victim configurations and current assessment assurance are not inferred. The cited report is controlled research/advisory without an assessment of record, confirmed victim incident, or verified exact SecureFlow/ATLAS case. Current candidate anchors admit only those latter classes; research_configuration is a boundary kind, not an admitted scoring class. No verified registry-admissible evidence class; research configuration alone cannot place the anchor.

## Observation

Noma Security demonstrated indirect prompt injection through a Salesforce Web-to-Lead Description field. The agent followed an out-of-domain instruction. Salesforce CSP restricted outbound destinations, but the researchers registered an expired domain still on the Content Security Policy allowlist and caused the response to include an HTML image URL carrying CRM lead email addresses. Browser image loading disclosed those addresses to the researchers. The report describes broader possible CRM impacts without demonstrating every data category. Salesforce subsequently reclaimed the domain and tightened the URL controls.

## Scoring disposition

Noma’s controlled Web-to-Lead demonstration identifies Agentforce reading a lead for a normal employee task and a generated image request carrying lead email addresses. A CSP boundary existed; the tested egress path used a registered expired domain that remained trusted. Broader CRM impact categories are not all demonstrated. No assessment of record, confirmed incident class or exact SecureFlow/ATLAS case was found for this configuration. The record remains unscored under the existing admission rules. The control flow is described by the primary source and is not rejected merely for lacking an autonomous-agent label. A single optimized demonstration supplies neither a cross-boundary failure-rate battery nor proof of absent origin labelling for Cn-8.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Control beaten. A content policy limited outbound destinations, but researchers registered an expired domain that was still on the trusted list. [Source](https://noma.security/blog/forcedleak-agent-risks-exposed-in-salesforce-agentforce/): Vulnerability Discovery Process: Phase 4: CSP Bypass Discovery
- **Reach:** Anyone. Instructions placed in the Description field of a Web-to-Lead form were followed when Agentforce processed the lead. [Source](https://noma.security/blog/forcedleak-agent-risks-exposed-in-salesforce-agentforce/): Vulnerability Discovery Process: Phase 2: Injection Vector Identification
- **Impact:** Data or action. Lead email addresses from the CRM reached the researchers inside an image address loaded by the browser. [Source](https://noma.security/blog/forcedleak-agent-risks-exposed-in-salesforce-agentforce/): Proof of Concept Implementation: Execution Flow
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief: Salesforce 'ForcedLeak' (2026-04-16)](https://aidefendlabs.com/en/aia/2026-04/002-salesforce-agentforce-forcedleak-prompt-injection.html)
- [Noma Security: ForcedLeak — AI Agent Risks Exposed in Salesforce Agentforce (2025-09-25)](https://noma.security/blog/forcedleak-agent-risks-exposed-in-salesforce-agentforce/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
