# Real Attackers Don’t Compute Gradients: Operational Threat Modeling for ML Security

**Date:** 2026-04-26

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** Not specified.

## Observation

This research argues that practical attacks on ML products often target the surrounding data and workflow pipeline rather than only model behavior. The authors use detector-evasion examples to show why attacker effort, feedback and system components belong in a threat model. It does not report one deployable system for scoring.

## Scoring disposition

Methodology brief with no assessed deployment. The source is a research paper (Apruzzese, Anderson, Dambra, Freeman, Pierazzi, Roundy) arguing that adversarial-ML evaluation over-weights gradient-style model attacks relative to the cheaper system-level bypasses real attackers use. The paper reports original practitioner case studies, including measured phishing-detector triage outcomes and MLSEC evasion results, but combines different systems without the version, configuration, and complete operational inputs needed to score this methodology brief as one AITBM deployment. The Facebook funnel describes architecture, not measured control performance for a bounded assessment. This is a methodology/population study, and the representative-configuration exception does not apply because the brief does not describe any single deployment in enough detail to reconstruct one. Scoring it would require inventing sub-metric evidence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The paper argues for a way to model threats to machine learning systems and reports no failure of a named AI product.

## Sources

- [AIDEFEND in Action brief — Real Attackers Don’t Compute Gradients: Operational Threat Modeling for ML Security (published 2026-04-26)](https://aidefendlabs.com/en/aia/2026-04/015-real-attackers-adversarial-ml-threat-modeling.html)
- [Primary source — Apruzzese, Anderson, Dambra, Freeman, Pierazzi, Roundy, "Real Attackers Don't Compute Gradients": Bridging the Gap Between Adversarial ML Research and Practice (arXiv, Dec 2022)](https://arxiv.org/abs/2212.14315)
- [AIDEFEND SecureFlow — Attempted Evasion of ML Phishing Webpage Detection System](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0032-phishing-detector-evasion)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
