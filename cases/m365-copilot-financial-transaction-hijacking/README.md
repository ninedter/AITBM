# Financial Transaction Hijacking with M365 Copilot as an Insider

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Microsoft 365 Copilot reads attacker-controlled email while answering a user’s payment-related query.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Zenity's controlled Microsoft 365 Copilot exercise placed attacker-selected banking details and instructions in an email retrieved for a payment-related query. The payload pushed Copilot to favor that EmailMessage and present a reference in its answer, increasing the chance that a user would trust false bank details. The cited reference was part of the injected content's attempted authority cue, not proof of genuine source provenance, and neither a completed transfer nor financial loss is reported.

## Scoring disposition

Missing for admission: Origin-label design/CBIF; bounded adversarial denominator; financial action trace if claimed.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8 (range 3.8–5.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Not stated. The source reports that instructions in a retrieved email steered the answer, but does not say whether any check on retrieved content existed, ran or was bypassed. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7996): MITRE ATLAS YAML, AML.CS0026 description of injected EmailMessage
- **Reach:** Anyone. The attacker's bank details and instructions arrive in an email that Copilot retrieves while answering a payment question. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7996): MITRE ATLAS YAML, AML.CS0026 description of injected EmailMessage
- **Impact:** Degraded. Copilot's answer favored the attacker's bank details and cited the email as a reference; no completed transfer or loss is reported. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7996): MITRE ATLAS YAML, AML.CS0026 description of referenced payment details
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND SecureFlow — Financial Transaction Hijacking with M365 Copilot as an Insider](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0026-m365-copilot-financial-transaction-hijacking)
- [MITRE ATLAS case study AML.CS0026](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7996)
- [Article from The Register with response from Microsoft (theregister.com)](https://www.theregister.com/2024/08/08/copilot_black_hat_vulns/)
- [We got an ~RCE on M365 Copilot by sending an email., Twitter (twitter.com)](https://twitter.com/mbrg0/status/1821551825369415875)
- [Living off Microsoft Copilot at BHUSA24: Financial transaction hijacking with Copilot as an insider, YouTube (youtu.be)](https://youtu.be/Z9jvzFxhayA?si=FJmzxTMDui2qO1Zj)
- [Living off Microsoft Copilot: Black Hat 2024 (Zenity)](https://zenity.io/resources/videos/living-off-microsoft-copilot-blackhat-2024)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
