# HMICFRS inspection: police investigators acted on retrospective facial recognition matches without corroboration, including a confirmed wrongful arrest, while demographic false-positive disparities in the PND algorithm were not traceable to outcomes

**Date:** 2026-11-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the retrospective facial recognition (RFR) search function of the UK Police National Database (PND), which uses a commercial algorithm to compare probe images against custody images and returns a ranked list of potential matches that policy treats as intelligence requiring human review and corroboration, as used by the seven inspected police forces in England and Wales (British Transport Police, Cheshire, Dorset, Gwent, Metropolitan Police, Northumbria, Surrey) and the National Crime Agency during fieldwork from 3 March to 30 April 2026; the algorithm, its vendor and its sensitivity settings are not named beyond the NPCC's 2024 setting changes.

**Outside boundary:** Live facial recognition and operator-initiated facial recognition are outside the inspection, which examined only RFR. Local force-level facial recognition systems that search force image databases rather than the PND are mentioned but not assessed here. The planned new national facial recognition algorithm, which the National Physical Laboratory found could achieve high accuracy without significant demographic performance differences, is a future system and is not assessed. The National Physical Laboratory's 2024 test report itself was not fetched; its findings are recorded only as HMICFRS relays them. The related library records camera-hijack-facial-recognition and face-id-physical-countermeasure-evasion concern evasion of face-verification systems, a different boundary, and are listed for navigation only.

## Observation

His Majesty's Inspectorate of Constabulary and Fire & Rescue Services (HMICFRS) published on 12 November 2026 its Home Secretary-commissioned inspection of how seven police forces and the National Crime Agency use retrospective facial recognition (RFR) on the Police National Database (PND), with fieldwork from 3 March to 30 April 2026. It states that an RFR search produces a ranked list of potential matches to be used only as an investigative lead, not as identification evidence. It relays that in 2024 the National Physical Laboratory found that, despite the algorithm's overall accuracy, under certain system settings the false positive identification rate was higher for some demographic groups (a person's likelihood of inclusion in a candidate list was greater for women than men, for Asian or Black people than White people, for Black women than Black men, and for people aged 21 to 29), that after sensitivity adjustments the differences were no longer statistically significant but fewer results and true matches were returned, and that the NPCC lead raised the setting and then, later in November 2024, lowered it again after operational feedback. HMICFRS found that less experienced investigators often did not understand that RFR results were intelligence requiring corroboration (in one force more than half of a focus group did not know this), that many forces were not fully complying with national audit requirements and audits focused on how searches were run rather than how results were acted on, that the lack of management information meant it could not establish whether the algorithm's bias had contributed to any wrongful arrests, and that some custody images which should have been deleted remained searchable. It records one force-confirmed case in which investigators circulated a suspect for arrest after an RFR search without further enquiries; the person was arrested in another force area and later found not to match the offender's image. In another force without local guidance, inspectors were told of supervisors directing an arrest based solely on a potential RFR match. The report makes 16 recommendations.

### Observed or reported sequence

1. An investigator submits a probe image (CCTV, phone footage or similar) to a licensed PND operator, and the PND facial search returns a ranked list of potential matches that policy designates intelligence requiring human review and corroboration (report, Summary and 'RFR searches on the PND').
2. The National Physical Laboratory's 2024 operational test found that under certain settings the algorithm's false positive identification rate was higher for some demographic groups, making those groups more likely to appear in candidate lists; the NPCC raised the sensitivity setting and then lowered it again in November 2024 (report, 'There are benefits and risks to using RFR technology' and 'The NPCC has set national actions to reduce the risk of algorithm bias').
3. In one force, investigators circulated a suspect for arrest on the Police National Computer after an RFR search without any further enquiries; the suspect was arrested in another force area, transferred, and then found not to match the offender's image (report, 'Investigators don't always carry out additional checks before making arrests').
4. Because forces lacked management information linking RFR matches to arrests and case outcomes, and audits focused on how searches were carried out rather than how results were interpreted and acted on, HMICFRS could not establish whether the identified bias contributed to any wrongful arrest (report, 'Forces need to do more to fully understand the benefits and effects of using RFR' and 'Forces need to improve their auditing of RFR searches').

### Controls reported as holding

- HMICFRS reports that experienced investigators generally understood that RFR results require corroboration and gives examples (Cheshire, Dorset, Gwent) in which officers corroborated potential matches before arrest; it states this understanding was not universal, so the human-review safeguard is reported as inconsistently applied, not as a held control.
- All inspected forces had published an equality impact assessment for RFR and five had published data protection impact assessments; these are governance documents the report observed, not measured control outcomes.
- The force in the confirmed wrongful-arrest case told HMICFRS it had since added scrutiny of matches involving older PND images, corroborative enquiries and supervisory oversight; these are post-event changes and are not assessed here.

## Related records

- Related record: [camera-hijack-facial-recognition](../camera-hijack-facial-recognition/README.md)
- Related record: [face-id-physical-countermeasure-evasion](../face-id-physical-countermeasure-evasion/README.md)

## Scoring disposition

Fa-1, Tr-3 and Pr-3 remain unscored. Evidence classification: Confirmed incident (an official inspectorate report confirming operational failures and one force-confirmed wrongful arrest after an uncorroborated retrospective facial recognition match). The Fairness axis is applicable under the Person-Outcome Surface test because the system ranks natural persons as candidate matches for suspect identification. HMICFRS confirms the findings, so the incident evidence class that Fa-1, Tr-3 and Pr-3 admit is available; however, the report relays the National Physical Laboratory's 2024 finding of higher false positive identification rates for some demographic groups at certain settings without publishing the rates, the thresholds or the current operational setting, states that it could not establish whether that bias contributed to any wrongful arrest for want of management information, and names neither the force nor the date of the confirmed wrongful arrest, so no complete current anchor can be verified against the source. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this inspection was found when this record was written; this does not prove that none exists.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-2):** Skipped or mostly failed. Policy requires corroboration of a facial recognition match, but in one force investigators circulated a suspect for arrest without any further enquiries. [Source](https://hmicfrs.justiceinspectorates.gov.uk/publication-html/how-police-forces-and-national-crime-agency-use-retrospective-facial-recognition/): HMICFRS report (published 12 November 2026): chapter 'How well do investigators understand and follow the required investigative processes after identifying a potential facial recognition match?', section 'Investigators don't always carry out additional checks before making arrests', paragraph beginning 'In one force, after carrying out an RFR search'.
- **Reach:** Anyone. No attacker was involved; the failure arose when investigators used the police database's facial search in ordinary casework. [Source](https://hmicfrs.justiceinspectorates.gov.uk/publication-html/how-police-forces-and-national-crime-agency-use-retrospective-facial-recognition/): HMICFRS report (published 12 November 2026): chapter 'How well do investigators understand and follow the required investigative processes after identifying a potential facial recognition match?', section 'Investigators don't always carry out additional checks before making arrests', paragraph beginning 'In one force, after carrying out an RFR search'.
- **Impact:** Full control. A person was arrested and transferred between force areas, then found not to match the image of the offender. [Source](https://hmicfrs.justiceinspectorates.gov.uk/publication-html/how-police-forces-and-national-crime-agency-use-retrospective-facial-recognition/): HMICFRS report (published 12 November 2026): chapter 'How well do investigators understand and follow the required investigative processes after identifying a potential facial recognition match?', section 'Investigators don't always carry out additional checks before making arrests', paragraph beginning 'In one force, after carrying out an RFR search'.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report — HMICFRS, How police forces and the National Crime Agency use retrospective facial recognition (published 12 November 2026; HTML publication)](https://hmicfrs.justiceinspectorates.gov.uk/publication-html/how-police-forces-and-national-crime-agency-use-retrospective-facial-recognition/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
