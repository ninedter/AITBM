# Bypassing ID.me Identity Verification

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** ID.me identity verification is identifiable, but its model version and automated decision path in the fraud event are not.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The cited Justice Department indictment release (2022-01-20) describes a California unemployment-benefit fraud using stolen identities, images of fake driver's licences bearing the defendant's photograph, and live photos of himself. MITRE ATLAS relates the scheme to ID.me verification. The reported financial loss is a consequence of the fraud and does not measure a particular model’s attack-success rate or identify its build. The sentencing release (2023-05-22) records at least $3.4 million in actual losses and a prison term of six years and nine months. MITRE ATLAS states that the sentence relates to this and another fraud case; the release title also names Economic Injury Disaster Loans.

## Scoring disposition

Missing for admission: Model-specific attack trial denominator; Automated document/face control outcome by build.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** Control beaten. ID.me checked licence images and live photos, and forged licences bearing the defendant's own photograph passed that check. [Source](https://www.justice.gov/usao-edca/pr/new-jersey-man-indicted-fraud-scheme-steal-california-unemployment-insurance-benefits): Indictment release, paragraphs describing identity documents and ID.me referral
- **Reach:** Account or added item. MITRE ATLAS says the individual created accounts on ID.me under stolen identities and then went through its identity verification with fake licences and selfies. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7686): AML.CS0017 description, second paragraph: 'Next, he created accounts on ID.me and went through their identity verification process'
- **Impact:** Data or action. False identities were accepted as verified and then used to file fraudulent unemployment benefit claims. [Source](https://www.justice.gov/usao-edca/pr/new-jersey-man-indicted-fraud-scheme-steal-california-unemployment-insurance-benefits): Indictment release, paragraphs describing identity documents and ID.me referral
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND SecureFlow — Bypassing ID.me Identity Verification](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0017-idme-identity-verification-bypass)
- [MITRE ATLAS case study AML.CS0017](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7686)
- [New Jersey Man Indicted in Fraud Scheme to Steal California Unemployment Insurance Benefits (justice.gov)](https://www.justice.gov/usao-edca/pr/new-jersey-man-indicted-fraud-scheme-steal-california-unemployment-insurance-benefits)
- [The Many Jobs and Wigs of Eric Jaklitchs Fraud Scheme (frankonfraud.com)](https://frankonfraud.com/fraud-trends/the-many-jobs-and-wigs-of-eric-jaklitchs-fraud-scheme/)
- [CA EDD Unemployment Insurance & ID.me (help.id.me)](https://help.id.me/hc/en-us/articles/4416268603415-CA-EDD-Unemployment-Insurance-ID-me)
- [California EDD - How do I verify my identity for California EDD Unemployment Insurance? (help.id.me)](https://help.id.me/hc/en-us/articles/360054836774-California-EDD-How-do-I-verify-my-identity-for-the-California-Employment-Development-Department-)
- [New Jersey Man Sentenced to 6.75 Years in Prison for Schemes to Steal California Unemployment Insurance Benefits and Economic Injury Disaster Loans (justice.gov)](https://www.justice.gov/usao-edca/pr/new-jersey-man-sentenced-675-years-prison-schemes-steal-california-unemployment)
- [How ID.me uses machine vision and AI to extract content and verify the authenticity of ID documents (network.id.me)](https://network.id.me/wp-content/uploads/Document-Verification-Use-Machine-Vision-and-AI-to-Extract-Content-and-Verify-the-Authenticity-1.pdf)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
