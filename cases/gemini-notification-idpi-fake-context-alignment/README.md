# Gemini Voice Assistant: When Phone Notifications Become Prompt Injection

**Date:** 2026-06-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** SafeBreach’s controlled Gemini Voice Assistant research used messaging notifications and misleading confirmation context to trigger connected actions. The combined language/link technique changes what the user hears relative to the tool-authorization context; the report also distinguishes a locally remapped-domain experiment from a real public-domain redirect.

**Outside boundary:** Unobserved downstream execution, victim configurations and current assessment assurance are not inferred. The cited report is controlled research/advisory without an assessment of record, confirmed victim incident, or verified exact SecureFlow/ATLAS case. Current candidate anchors admit only those latter classes; research_configuration is a boundary kind, not an admitted scoring class. No verified registry-admissible evidence class; research configuration alone cannot place the anchor. The confirmation-context check is an approval/context check, not a role check. Its bypass does not establish the full Cn-2 0.25 anchor; Cn-2 is applicable UNKNOWN.

## Observation

SafeBreach demonstrated prompt attacks hidden in notifications consumed by Gemini Voice Assistant. Foreign-language and muted-link techniques could make the backend interpret a confirmation turn against an instruction the user did not meaningfully see or hear, with controlled actions such as opening a URL or launching an intent. The demonstrated mismatch concerns the assistant's interpretation of lower-trust notification content. Assigning control responsibility to the platform provider or enterprise adopter is a defensive recommendation, not an observed outcome of the experiments.

## Scoring disposition

SafeBreach’s controlled Gemini Voice Assistant research used messaging notifications and misleading confirmation context to trigger connected actions. The combined language/link technique changes what the user hears relative to the tool-authorization context; the report also distinguishes a locally remapped-domain experiment from a real public-domain redirect. No assessment of record, confirmed incident class or exact SecureFlow/ATLAS case was found for this configuration. The record remains unscored under the existing admission rules. A confirmation-context check is not evidence of basic role checks for Cn-2. The demonstrations do not supply cross-boundary rates or an audit-field inventory, and a muted question does not establish a complete explanation-quality anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Foreign-language text and muted links got past the confirmation step by making the user's reply count as approval of an instruction they had not understood. [Source](https://www.safebreach.com/blog/gemini-voice-assistant-prompt-injection-exploit): Fake Context Alignment: Bypassing Delayed Tool Invocation Mitigations
- **Reach:** Anyone. The hidden instructions arrived in messaging notifications that the assistant reads in normal use. [Source](https://www.safebreach.com/blog/gemini-voice-assistant-prompt-injection-exploit): The Research Process: Exploiting Notifications & Bypassing Mitigations
- **Impact:** Data or action. In the controlled tests the assistant carried out actions such as opening a web address or launching an intent. [Source](https://www.safebreach.com/blog/gemini-voice-assistant-prompt-injection-exploit): Fake Context Alignment: Bypassing Delayed Tool Invocation Mitigations
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — Gemini Voice Assistant: When Phone Notifications Become Prompt Injection](https://aidefendlabs.com/en/aia/2026-06/003-gemini-notification-idpi-fake-context-alignment.html)
- [Primary source — Gemini's Secret Affair: Exploiting Gemini Voice Assistant Through Instant Messaging Apps (2026-06-03)](https://www.safebreach.com/blog/gemini-voice-assistant-prompt-injection-exploit)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
