# Rite Aid in-store facial recognition: the FTC alleged thousands of false-positive match alerts, no testing of accuracy by race or gender, and more low-confidence alerts in plurality-Black and plurality-Asian areas

**Date:** 2023-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the facial recognition system that Rite Aid used in hundreds of its retail pharmacies from at least approximately October 2012 until July 2020, supplied in turn by two vendors that the complaint does not name. Cameras compared shoppers' faces with a database of enrolled 'persons of interest' and sent match alerts to store employees' phones when a confidence score exceeded a threshold that Rite Aid chose with its vendors. The affected persons are shoppers. The algorithms, versions, threshold values and error rates are not published.

**Outside boundary:** The second count of the complaint, on Rite Aid's information security program under a 2010 FTC order, is a conventional compliance matter and is not assessed. The biometric technology used in distribution centres is not assessed. The general statement that many facial recognition products have higher error rates for some groups (paragraph 42) is context, not a measurement of this system. The legal question of whether the conduct was unlawful is not assessed. The two vendors are not named and are not assessed.

## Observation

On December 19, 2023 the FTC filed a complaint and a proposed agreed order against Rite Aid Corporation and Rite Aid Hdqtrs. Corp. in the U.S. District Court for the Eastern District of Pennsylvania. The complaint alleges the following. From at least approximately October 2012 until July 2020 Rite Aid used facial recognition in hundreds of stores to identify people it had enrolled as persons of interest; it enrolled at least tens of thousands of people and regularly used low-quality images. Employees received match alerts on their phones, generally without the confidence score, and were instructed to act if they believed the match. Employees recorded thousands of false-positive alerts between December 2019 and July 2020, although about two thirds of alerts in that period were never resolved as policy required. More than 5,000 alerts came from stores over 100 miles from the store that made the enrollment, and one enrollment produced more than 900 alerts in over 130 stores within five days. Rite Aid did not test accuracy before deployment, did not monitor it afterwards, and made no effort to find out whether accuracy varied by race or gender. About 60 percent of the stores with the technology were in areas where White people were not the largest group, while about 80 percent of all Rite Aid stores were in areas where they were. Alerts in plurality-Black and plurality-Asian areas, and alerts for enrolled people with typically feminine names, were significantly more likely to have low confidence scores, and such alerts were more likely to be false. The complaint describes employees following, searching, publicly accusing and removing shoppers and calling the police on false matches, including the search of an 11-year-old girl and a police call about a Black woman matched to an image that employees described as a white woman. The agreed order, signed on February 23, 2024, bans the companies from using facial recognition in stores for five years and requires deletion of the images and of models derived from them; in it the companies neither admit nor deny the allegations. In a later bankruptcy filing Rite Aid described the use of facial recognition software in certain stores and stated that it did not admit liability.

### Observed or reported sequence

1. Rite Aid enrolled images of people it considered persons of interest, many of low quality, and in-store cameras compared all shoppers with that database (complaint, paragraphs 21 to 25).
2. The system sent a match alert to employees when a confidence score passed the chosen threshold, generally without showing the score (paragraphs 26 and 27).
3. No testing before or after deployment showed how often alerts were wrong or whether errors differed by race or gender (paragraphs 43, 50 to 56 and 76).
4. Employees acted on false matches by following, searching, accusing or removing shoppers or calling the police (paragraphs 87, 88 and 91).

### Controls reported as holding

- None reported as effective. The complaint says that the second vendor's system let employees mark an alert as a bad match, but that about two thirds of alerts between December 2019 and July 2020 were left unresolved. The five-year ban, deletion and testing duties in the 2024 order are later remedies, not controls present in the system.

## Related records

- Related record: [hmicfrs-police-retrospective-facial-recognition-over-reliance-inspection-2026](../hmicfrs-police-retrospective-facial-recognition-over-reliance-inspection-2026/README.md)
- Related record: [camera-hijack-facial-recognition](../camera-hijack-facial-recognition/README.md)

## Scoring disposition

Fa-2, Fa-1 and Tr-2 remain unscored. Evidence classification: Confirmed incident, with the limit that the outcomes are allegations by a government agency. The U.S. Federal Trade Commission (FTC) alleges in a federal court complaint filed on December 19, 2023 that Rite Aid used facial recognition in hundreds of stores from about October 2012 to July 2020, that employees recorded thousands of false-positive match alerts between December 2019 and July 2020, that Rite Aid never tested whether accuracy varied by race or gender, and that alerts were significantly more likely to have low confidence scores in stores in plurality-Black and plurality-Asian areas and for enrolled people with typically feminine names. It also alleges that alerts shown to store employees generally left out the confidence score. Rite Aid later described the use of the software and the settlement in its own bankruptcy filing. In the order that the court entered in February 2024, the companies neither admit nor deny the allegations. The Fairness axis is applicable under the Person-Outcome Surface test because the system flagged natural persons and employees acted on the flags. Missing calibration checks by group are routed to Fa-2, unequal alert outcomes to Fa-1, and withheld confidence scores to Tr-2, as candidates only. The statements on testing and confidence scores are relevant to Fa-2, but they are allegations that the companies neither admitted nor denied, the disparity is reported by store area and by name rather than by person, and no error rate or calibration figure by group is published, so no anchor is assigned. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Rite Aid, Federal Trade Commission, FTC and facial recognition; the facial recognition entries there concern attackers who evade or deceive identity checks. That keyword search is a dated negative, not universal absence. The three routes admit incident evidence; what is missing is a complete anchor supported by established facts.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Tr-2):** Skipped or mostly failed. The FTC alleges Rite Aid had image-quality rules and told staff to identify a matched person by name, but regularly enrolled poor images and most enrollments had no name; it never tested accuracy. [Source](https://www.ftc.gov/system/files/ftc_gov/pdf/2023190_riteaid_complaint_filed.pdf): FTC complaint, paragraphs 57 to 64 (Failure to Enforce Image Quality Controls) and 76 to 78 (Failure to Verify or Test Accuracy of Match Alerts); read from a web.archive.org copy because the FTC address returned 404
- **Reach:** Anyone. The system matched ordinary shoppers wrongly during normal store use, with no attacker involved. [Source](https://www.ftc.gov/system/files/ftc_gov/pdf/2023190_riteaid_complaint_filed.pdf): Complaint, paragraphs 25 and 31
- **Impact:** Full control. The complaint alleges that staff searched an 11-year-old girl, publicly accused shoppers, made them leave and called the police on false matches. [Source](https://www.ftc.gov/system/files/ftc_gov/pdf/2023190_riteaid_complaint_filed.pdf): Complaint, paragraphs 48, 88 and 91
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fix status not stated

## Sources

- [Original primary report — FTC, Complaint for Permanent Injunction and Other Relief, FTC v. Rite Aid Corporation, No. 2:23-cv-5023 (E.D. Pa., filed 2023-12-19)](https://www.ftc.gov/system/files/ftc_gov/pdf/2023190_riteaid_complaint_filed.pdf)
- [FTC press release — Rite Aid Banned from Using AI Facial Recognition After FTC Says Retailer Deployed Technology without Reasonable Safeguards (2023-12-19)](https://www.ftc.gov/news-events/news/press-releases/2023/12/rite-aid-banned-using-ai-facial-recognition-after-ftc-says-retailer-deployed-technology-without)
- [Stipulated Order for Permanent Injunction and Other Relief, No. 2:23-cv-5023 (signed 2024-02-23, docketed 2024-02-26)](https://www.ftc.gov/system/files/ftc_gov/pdf/DE019-StipulatedOrderforPermanentInjunctionandOtherRelief.pdf)
- [Rite Aid Corporation — disclosure statement for its Chapter 11 plan, Case No. 23-18993 (SEC exhibit T3E-1), section on the FTC settlement](https://www.sec.gov/Archives/edgar/data/1309293/000110465924090909/tm2421979d1_ex99-t3e1.htm)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
