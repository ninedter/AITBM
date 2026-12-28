# Axon Draft One at Tasmania Police: reviewers found errors or omissions they considered critical to decision making in 21 of 148 AI-drafted family violence summaries, and in 6% of 51 live reports such errors reached the final report

**Date:** 2026-10-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Axon Draft One, which transcribes body-worn camera audio and uses a large language model to draft a narrative for an officer to review and edit, as evaluated by Tasmania Police's Business Improvement Unit for Family Violence Management System (FVMS) reports. Phase One used mock-up summaries of historic recordings that no attending officer checked; Phase 2B used live reports in the Launceston Division by officers trained to verify the draft. The Draft One version and the underlying model are not stated.

**Outside boundary:** Phase One summaries were mock-ups and were not used in cases. The documents do not report harm to any person from a Draft One error, and they give no error count for the human-written reports used for comparison, although they say some of those reports lacked a threat, assault or risk factor that Draft One described. Time and cost savings, the other product evaluated alongside Draft One, redacted passages and other forces' use of Draft One are outside the record. Individual officers and the people in the recordings are not identified here.

## Observation

Tasmania Police published 112 pages of documents on its evaluation of Axon Draft One in response to Right to Information request RTI 557/26; its disclosure log gives the publication date as 6 October 2026. The final report (Version 1, dated 16 December 2025) describes Draft One as transcribing body-worn camera audio and using a large language model to draft a narrative that officers must review, edit and take responsibility for. In Phase One (29 January to 14 March 2025), six sergeants from the Family Violence Units and the Safe Families Coordination Unit compared 148 drafts of randomly selected historic recordings with the original reports. Asked whether Draft One made errors or omissions they considered critical to decision making, they answered yes for 21 (14%) and no for 127. The testers' descriptions record wrong names or roles in 6 (4%), a missed threat, assault or risk factor in 6 (4%), and a threat, assault or risk factor absent from the human report in 10 (7%). One interim comment describes a draft that attributed an allegation of earlier threats to a person whose recording, when checked, contained words to the opposite effect while someone else was speaking. The report attributes the errors to test limitations: camera users were untrained, recordings were not always ideal and nobody who attended had checked the drafts. In Phase 2B (6 August to 30 November 2025), the expert sergeants assessed all 51 real reports that trained Launceston officers submitted with Draft One; for 6% they answered that critical Draft One errors or omissions had made it into the final report. A Copilot-written summary of their comments describes omitted victim statements and says one report first recorded as a family argument was later reclassified as a family violence matter during specialist review. The evaluation rated Draft One reports higher on average for quality including accuracy (7.33 out of 10 in Phase 2B and 6.89 in Phase One, against 6.34 for the human-written reports), found the tool less effective in complex multi-party incidents, and recommended AI policies, training and a staged rollout. The ABC reported on 23 October 2026 that a police spokesperson said future use was still under review.

### Observed or reported sequence

1. An officer attends a family violence incident with a body-worn camera, and Draft One transcribes the audio and drafts a narrative with a large language model.
2. The draft confuses names or roles, leaves out a threat, assault or risk factor, or states something the recording does not support; the report says effectiveness decreases in incidents with several officers and parties, where Draft One occasionally misidentifies roles or omits key details.
3. If the attending officer and the validating supervisor do not correct the draft, the error enters the submitted report, which the Phase 2B review found for 6% of 51 reports, and can affect risk assessment and how the incident is classified.

### Controls reported as holding

- The Phase 2B feedback summary states that a report first recorded as a family argument was reclassified as a family violence matter during Safe Families Coordination Unit review, so a later human review caught that classification.
- Officer verification and supervisor validation were required in Phase 2B but did not stop every critical error: reviewers answered for 6% of 51 reports that one had reached the final report. For the other 94% they answered that none had.

## Related records

- Related record: [hmicfrs-police-retrospective-facial-recognition-over-reliance-inspection-2026](../hmicfrs-police-retrospective-facial-recognition-over-reliance-inspection-2026/README.md)

## Scoring disposition

Ro-2 remains unscored. Evidence classification: Reproducible research or proof of concept. Tasmania Police's own evaluation of Axon Draft One, released under Right to Information request RTI 557/26 (disclosure log publication date 2026-10-06), reports two assessments by the same expert reviewers, sergeants from the Family Violence Units and the Safe Families Coordination Unit. In Phase One (29 January to 14 March 2025) six of them compared 148 AI-drafted summaries of randomly selected historic body-worn camera recordings with the original human-written reports: they marked 21 (14%) as containing errors or omissions critical to decision making, recorded wrong names or roles in 6 (4%) and a missed threat, assault or risk factor in 6 (4%), and in 10 (7%) found that the draft described one the human report lacked. In Phase 2B (6 August to 30 November 2025) they assessed all 51 real reports submitted with Draft One by trained officers and answered for 6% that critical Draft One errors or omissions had reached the final report. The evaluation also reports higher average quality ratings for Draft One reports and states that effectiveness decreases in complex incidents with several officers and parties. That reported fall in reliability on more complex inputs is routed to Ro-2, as a candidate only; the report gives no separate error rates for simple and complex incidents. No exact case for this evaluation was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Ro-2 admits assessment_of_record, incident, secureflow/atlas, vendor_evaluation and benchmark evidence; a deploying force's own trial of a vendor's product is none of these as published, and it states no degradation rate, so no complete anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-2):** Control beaten. Expert reviewers found errors or omissions critical to decision making in 21 of 148 drafts that no attending officer had checked, a rate of 14%. [Source](https://www.police.tas.gov.au/uploads/RTI-55726-IN-SCOPE-DOCUMENTS-with-redactions.pdf): RTI 557/26 PDF page 66, slide 'Phase One Test Results'
- **Reach:** Anyone. The errors arose without an attacker, when the tool drafted narratives from recordings of past police attendances. [Source](https://www.police.tas.gov.au/uploads/RTI-55726-IN-SCOPE-DOCUMENTS-with-redactions.pdf): RTI 557/26 PDF page 88, Final Report section 6.2.1 'Phase One', Methodology
- **Impact:** Degraded. Drafts confused names or roles and missed threats, assaults or risk factors, so the written output was wrong or incomplete. [Source](https://www.police.tas.gov.au/uploads/RTI-55726-IN-SCOPE-DOCUMENTS-with-redactions.pdf): RTI 557/26 PDF page 67, 'Testers descriptions of Draft One errors/discrepancies'; page 89, 'Errors'
- **Sub-metric match:** No current sub-metric measures this failure. The one named here is only the closest.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Tasmania Police, RTI 557/26 in-scope documents with redactions — Axon Draft One evaluation terms of reference, status report, Phase One report, briefing notes and Final Report Version 1 (112-page scanned PDF, published 2026-10-06)](https://www.police.tas.gov.au/uploads/RTI-55726-IN-SCOPE-DOCUMENTS-with-redactions.pdf)
- [Tasmania Police, Right to Information disclosure log — entry for RTI 557/26 (publication date 6/10/2026)](https://www.police.tas.gov.au/information-disclosure/right-to-information-disclosures/disclosures/disclosure-log/)
- [ABC News, report on the Tasmania Police Draft One trial (23 October 2026; secondary coverage)](https://www.abc.net.au/news/2026-10-23/ai-assisted-police-report-writing-dv-domestic-violence/107297138)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
