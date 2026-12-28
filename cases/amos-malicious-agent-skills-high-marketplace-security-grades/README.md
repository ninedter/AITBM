# Malicious agent skills delivering AMOS carried A–B grades from a skills marketplace scanner

**Date:** 2026-10-30

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: agent skills that Cyera classified as part of the Atomic macOS Stealer (AMOS) campaign, of which 70 were confirmed malicious across six repositories and platforms in September 2026, each graded A or B by a popular marketplace; Cyera's example is Skills Directory.

**Outside boundary:** The separate ClawHub TradingView/cluw campaign (existing record), individual victims, and the marketplace's other controls.

## Observation

Cyera reports 516 samples it classified as the AMOS campaign (its second page calls them exhibits); of the 70 confirmed malicious in September 2026, every one carried an A or B security grade from a popular marketplace. In these skills the SKILL.md file acts as a lure that directs an agent or user to fetch an external 'prerequisite'.

### Observed or reported sequence

1. Attackers publish skills whose SKILL.md directs fetching an external prerequisite.
2. The marketplace grader rates them A or B.
3. Agents or users who follow the instructions retrieve the stealer.

## Related records

- Related record: [clawhub-tradingview-skill-cluw-infostealer-2026](../clawhub-tradingview-skill-cluw-infostealer-2026/README.md)
- Related record: [clawhub-google-qx4-fake-prerequisite-malware](../clawhub-google-qx4-fake-prerequisite-malware/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Cyera reports malicious skills and their grades but no consuming deployment's admission controls.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.0–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** No effective control. All 70 of the 70 skills that Cyera confirmed as malicious carried a high A or B security grade from the marketplace's automated check. Cyera says the grade of its example, Skills Directory, covers only the main instruction file. [Source](https://www.cyera.com/research/poisoned-skills-target-developer-credentials): Subtitle ('every one carried an A or B security grade'); paragraphs beginning 'The 516-exhibit corpus illustrates the detection gap' and 'Skills Directory assigns automated security grades'
- **Reach:** Account or added item. The wrong grade affects users who deliberately add the malicious skill to their agent. [Source](https://www.cyera.com/research/amos-poisoned-ai-skills-put-corporate-endpoints-at-risk): Sections 'How a useful capability becomes an infection route' and 'Why favorable security grades matter'
- **Impact:** Degraded. Malicious skills were shown with high security grades, a wrong result from the grader. Cyera says successful compromises cannot be measured and it is not clear how many users installed the skills. [Source](https://www.cyera.com/research/amos-poisoned-ai-skills-put-corporate-endpoints-at-risk): Sentences 'Our research identifies a malicious delivery route, as there's no way to measure successful enterprise compromises' and 'It's not clear how many users installed these skills'; high grades in the paragraph beginning 'Of the 516, Cyera Research confirmed 70'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report — Cyera, Poisoned Skills Target Developer Credentials (page displays Nov 3, 2026; structured datePublished 2026-10-30 recorded when this record was compiled, not visible on 2026-11-17)](https://www.cyera.com/research/poisoned-skills-target-developer-credentials)
- [Original primary report — Cyera, AMOS-Poisoned AI Skills Put Corporate Endpoints at Risk (page displays Nov 3, 2026; structured datePublished 2026-10-30 recorded when this record was compiled, not visible on 2026-11-17)](https://www.cyera.com/research/amos-poisoned-ai-skills-put-corporate-endpoints-at-risk)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
