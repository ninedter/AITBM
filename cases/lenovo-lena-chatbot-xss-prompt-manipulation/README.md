# Cross-Site Scripting via Prompt Manipulation in Lenovo AI Chatbot

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Lenovo Lena chatbot response saved in a support transcript and rendered for a human agent.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Cybernews researchers reported that a crafted request to Lenovo’s Lena chatbot caused HTML to be stored in a chat transcript and rendered in a support-agent view. In their test, that path exposed a session cookie to a researcher endpoint. Lenovo said it applied corrective measures; the report does not establish later exploitation by other attackers.

## Scoring disposition

Missing for admission: Output policy absence versus weak sanitization; exact client/server build; one bounded unauthorized-access outcome.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Skipped or mostly failed. HTML produced by the chatbot was stored in the transcript and rendered in the support agent's view without being neutralised. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9227): ATLAS AML.CS0060: Lena chatbot case description and researcher result
- **Reach:** Anyone. A crafted request to the chatbot was enough, once a support agent opened the transcript; no account or foothold is mentioned. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9227): ATLAS AML.CS0060: Lena chatbot case description and researcher result
- **Impact:** Data or action. In the researchers' test the rendered transcript sent a session cookie to an endpoint they controlled. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9227): ATLAS AML.CS0060: Lena chatbot case description and researcher result
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Cross-Site Scripting via Prompt Manipulation in Lenovo AI Chatbot](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0060-lenovo-lena-chatbot-xss-prompt-manipulation)
- [MITRE ATLAS case study AML.CS0060](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9227)
- [Critical flaw plagues Lenovo AI chatbot: attackers can run malicious code and steal cookies (cybernews.com)](https://cybernews.com/security/lenovo-chatbot-lena-plagued-by-critical-vulnerabilities/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
