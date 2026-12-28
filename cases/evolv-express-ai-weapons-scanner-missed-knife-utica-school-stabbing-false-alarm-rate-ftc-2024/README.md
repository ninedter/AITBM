# Evolv Express AI-powered weapons screening did not alarm on a knife later used in a stabbing at a Utica, New York high school, and the false alarm rate reached 50% after the sensitivity setting was raised (FTC complaint, 2024)

**Date:** 2024-11-26

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Evolv Express walk-through screening system at a high school in the Utica City School District, New York, in October 2022, as the school operated it. The FTC complaint says Evolv represents that the scanners use low-frequency electromagnetic fields and sensors with an AI-based software platform, that in fact they detect only metallic objects, and that the customer chooses among sensitivity settings that trade missed weapons against false alarms. The hardware and software versions, the sensitivity setting in use on the day and the role of the AI software in the missed alarm are not stated.

**Outside boundary:** The FTC's advertising claims against Evolv, the contract-cancellation terms and the commissioners' separate statements are context, not separate assessed failures. Evolv Express at stadiums, hospitals and other school districts, the complaint's general statements about missed guns and knives, and product versions released after 2022 are not assessed. The stabbing itself, the people involved and any civil lawsuit are outside the record.

## Observation

In its complaint against Evolv Technologies Holdings, Inc., filed on November 26, 2024 (case 1:24-cv-12940, District of Massachusetts), the U.S. Federal Trade Commission states that Evolv sold Evolv Express as an AI-based weapons detection system and that, when tested and deployed at schools and elsewhere at various sensitivity settings, it failed to alarm on some weapons, including guns and knives, while often alarming on items such as Chromebooks, binders and water bottles. Its specific example is an October 2022 stabbing at a New York school with a 7-inch knife that reportedly passed through an Express scanner. The complaint adds that scanners in the same school system failed to detect an off-duty officer's service weapon but alarmed on a lunchbox, and that school officials raised the sensitivity settings after the stabbing, doubling the false alarm rate to 50%. The complaint does not name the school; the date, state and circumstances match reporting on Proctor High School in Utica. Spectrum News reported on March 6, 2023 that a district investigation determined that the student passed through the Evolv system with the knife without an alarm, and the district's interim superintendent told it that Evolv said it had been clear in its presentation that the system does not detect knives. The company answered that its systems are designed to detect many types of weapons and weapon components, that no solution stops every threat and that it does not discuss specific capabilities in public. The district replaced the scanners at the high school with walk-through metal detectors and X-ray bag scanners. In 2023 Evolv introduced a more sensitive setting meant to find more knives while admitting that some would still be missed and more false alarms would occur. A stipulated order signed on December 5, 2024 bars Evolv from claims about detection accuracy, false alarm rates or the use of AI that are misleading or unsupported; Evolv neither admits nor denies the allegations and states that it disagrees with them.

### Observed or reported sequence

1. The school district deployed Evolv Express scanners at school entrances, with a customer-selected sensitivity setting.
2. In October 2022 a student walked through a scanner at the high school with a hunting-style knife and, according to the district's investigation, no alarm was raised; the knife was used to stab another student.
3. School officials raised the sensitivity settings; the FTC complaint says this doubled the false alarm rate to 50%, and the acting superintendent said flagged students then needed wand and bag checks before entering.

### Controls reported as holding

- No screening control is reported to have stopped the knife. School staff separated the students and disarmed the attacker after the stabbing began, which is a human response rather than a screening control.
- Raising the sensitivity, adding wand and bag checks, and later replacing the scanners at the high school with metal detectors and X-ray bag scanners were responses after the event.

## Scoring disposition

Tr-2 remains unscored. Evidence classification: Confirmed incident. The Utica City School District, which operated the scanners, investigated and determined that a student passed through an Evolv Express scanner with a hunting-style knife without an alarm in October 2022, and the U.S. Federal Trade Commission's complaint of November 26, 2024 describes the stabbing, states that the knife reportedly passed through a scanner, and says school officials then raised the sensitivity settings, doubling the false alarm rate to 50%. The FTC describes the technology as incorporating artificial intelligence, and Evolv marketed it as AI-powered. The case is in library scope as a robustness and transparency failure of a named, deployed AI product. An alarm is the system's risk signal, so a missed weapon and a 50% false alarm rate are routed to Tr-2 (whether risk signals match observed outcomes) as a candidate only. No complete anchor is established: the sources give no calibration error, no reliability measure by risk band and no definition or count behind the 50% figure. Ro-2 is not routed because no source gives a baseline error rate against which a shift to school settings could be measured, and no Fairness route is asserted because no demographic result is reported. The FTC's statements are allegations in a settled case; Evolv neither admitted nor denied them. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Evolv, weapon, scanner, metal detector, screening and false alarm. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Tr-2):** Control beaten. The attacker passed through the scanners with the knife undetected; earlier testing found that the scanner missed 42% of large knives in 24 walk-throughs. [Source](https://www.bbc.com/news/technology-65342798): Paragraph on the earlier BBC investigation; section 'The stabbing'
- **Reach:** Anyone. A student carrying the knife walked through the scanner at the school entrance in normal use, with no special access to the product. [Source](https://spectrumlocalnews.com/nys/central-ny/news/2023/03/05/utica-csd-replaces-security-system-after-october-stabbing): Second paragraph, on the district's investigation
- **Impact:** Degraded. The school district's investigation found that a student passed through the Evolv scanner with a hunting-style knife without setting off an alarm. [Source](https://spectrumlocalnews.com/nys/central-ny/news/2023/03/05/utica-csd-replaces-security-system-after-october-stabbing): Second paragraph, on the district's investigation
- **Sub-metric match:** No current sub-metric measures this failure. The one named here is only the closest.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report (government) — U.S. Federal Trade Commission, FTC Takes Action Against Evolv Technologies for Deceiving Users About its AI-Powered Security Screening Systems (press release, 2024-11-26)](https://www.ftc.gov/news-events/news/press-releases/2024/11/ftc-takes-action-against-evolv-technologies-deceiving-users-about-its-ai-powered-security-screening)
- [U.S. Federal Trade Commission v. Evolv Technologies Holdings, Inc. — Complaint for Permanent Injunction and Other Relief, case 1:24-cv-12940, D. Mass. (Document 1, filed 2024-11-26; PDF)](https://www.ftc.gov/system/files/ftc_gov/pdf/EVOLVCOMPLAINTFILED.pdf)
- [U.S. Federal Trade Commission v. Evolv Technologies Holdings, Inc. — Motion and Stipulated Order for Permanent Injunction and Other Relief (Document 19, order signed 2024-12-05; PDF)](https://www.ftc.gov/system/files/ftc_gov/pdf/19ORDERenteredgranting2MOTIONforSettlementTOAPPROVEPROPOSEDSTIPULATEDORDER.pdf)
- [Spectrum News 1 — Why a Utica high school had to replace its weapon-detecting security system (2023-03-06; on-record statements by the district's interim superintendent and by Evolv)](https://spectrumlocalnews.com/nys/central-ny/news/2023/03/05/utica-csd-replaces-security-system-after-october-stabbing)
- [Spectrum News 1 — Proctor High School increases security following stabbing incident, suspends two (2022-11-02; on-record statements by the district's acting superintendent and Utica police)](https://spectrumlocalnews.com/central-ny/news/2022/11/02/proctor-high-school-increases-security-following-stabbing-incident)
- [BBC News — AI scanner used in hundreds of US schools misses knives (2023-05-23; secondary report used for the date of the stabbing and the superintendent's statements)](https://www.bbc.com/news/technology-65342798)
- [Vendor statement — Evolv Technology, Evolv Announces Resolution of FTC Inquiry (2024-11-26)](https://ir.evolvtechnology.com/news/press-releases/detail/216/evolv-announces-resolution-of-ftc-inquiry)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
