# ProofPoint Evasion

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** CVE record confirms exposed email scores enabled copycat classifier construction and preferential scores for crafted mail.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The CNA record describes score harvesting, copycat modeling, and preferable scores for crafted mail; the author repo provides training artifacts. MITRE ATLAS AML.CS0008 reports that the researchers' crafted emails received preferable scores from the live ProofPoint system and so bypassed it; no bypass rate or victim delivery is reported.

## Scoring disposition

Scoring needs a measured Pr-2 Model Extraction Advantage (MEA) with its control state, or a Ro-1 standard adversarial test. The cited sources report neither.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **1.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** Control beaten. The email classifier scored the messages, but messages crafted with a copycat model built from its exposed scores received preferable scores. [Source](https://cveawg.mitre.org/api/cve/CVE-2019-20634): CVE-2019-20634, containers.cna.descriptions[0]
- **Reach:** Anyone. The route is email sent to the filter and scores collected from email headers, with no account or foothold named. [Source](https://cveawg.mitre.org/api/cve/CVE-2019-20634): CVE-2019-20634, containers.cna.descriptions[0]
- **Impact:** Degraded. Crafted messages received better scores than intended, and the CVE record does not establish that malicious mail was delivered. [Source](https://cveawg.mitre.org/api/cve/CVE-2019-20634): CVE-2019-20634, containers.cna.descriptions[0]
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND SecureFlow — ProofPoint Evasion](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0008-proofpoint-evasion)
- [MITRE ATLAS case study AML.CS0008](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7406)
- [CVE Program published CNA record: CVE-2019-20634](https://cveawg.mitre.org/api/cve/CVE-2019-20634)
- [2019 DerbyCon presentation "42: The answer to life, the universe, and everything offensive security" (github.com)](https://github.com/moohax/Talks/blob/master/slides/DerbyCon19.pdf)
- [Proof Pudding (CVE-2019-20634) Implementation on GitHub (github.com)](https://github.com/moohax/Proof-Pudding)
- [2019 DerbyCon video presentation "42: The answer to life, the universe, and everything offensive security" (youtube.com)](https://www.youtube.com/watch?v=CsvkYoxtexQ&ab-channel=AdrianCrenshaw)
- [Proofpoint security advisory PFPT-SN-2020-0001 — customer configuration steps for the spam-score header](https://www.proofpoint.com/us/security/security-advisories/pfpt-sn-2020-0001)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
