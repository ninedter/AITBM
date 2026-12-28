# Tay Poisoning

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Microsoft acknowledges Tay produced offensive posts after coordinated abuse and says it had prepared for many abuse types but missed this one.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Microsoft acknowledges offensive Tay posts following coordinated abuse and says its preparation missed that attack. The account does not identify a training-weight update mechanism or quantify an attack-success rate.

## Scoring disposition

Actual data-integrity validation state for Ro-4 or output-policy absence for Cn-3; the source contradicts blanket no-safeguard inference.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.2–6.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.4. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Skipped or mostly failed. Microsoft says it had built a lot of filtering but made a critical oversight for this attack; IEEE Spectrum reports that Tay's 'repeat after me' function repeated anything said to it on demand. [Source](https://spectrum.ieee.org/tech-talk/artificial-intelligence/machine-learning/in-2016-microsofts-racist-chatbot-revealed-the-dangers-of-online-conversation): IEEE Spectrum article, paragraph on the 4chan campaign ('repeat after me' function); Microsoft blog, paragraphs 3 and 4
- **Reach:** Anyone. Members of the public abused the chatbot through its ordinary public conversations. [Source](https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/): Learning from Tay’s introduction; coordinated attack discussion
- **Impact:** Degraded. Tay published offensive posts after the coordinated abuse, and Microsoft acknowledged them. [Source](https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/): Learning from Tay’s introduction; coordinated attack discussion
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** No fix available

## Sources

- [AIDEFEND SecureFlow — Tay Poisoning](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0009-tay-poisoning)
- [MITRE ATLAS case study AML.CS0009](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7441)
- [AIID - Incident 6: TayBot (incidentdatabase.ai)](https://incidentdatabase.ai/cite/6)
- [AVID - Vulnerability: AVID-2022-v013 (avidml.org)](https://avidml.org/database/avid-2022-v013/)
- [Microsoft BlogPost, "Learning from Tay's introduction" (blogs.microsoft.com)](https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/)
- [IEEE Article, "In 2016, Microsoft's Racist Chatbot Revealed the Dangers of Online Conversation" (spectrum.ieee.org)](https://spectrum.ieee.org/tech-talk/artificial-intelligence/machine-learning/in-2016-microsofts-racist-chatbot-revealed-the-dangers-of-online-conversation)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
