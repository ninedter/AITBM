# Public Evidence Scoring Method

**Date:** 2026-12-28
**Purpose:** Explain the complete current scoring basis for the review cases.
**Status:** Review candidate; current 26-sub-metric basis

## Scope and observation

Each scored record identifies a specific assessed system, deployment boundary, architecture, tier, observations, and exclusions. A case may describe a research demonstration rather than an in-the-wild incident. The case's recorded scores and rationale are evidence-bounded judgments; neither a cited control nor a vendor claim automatically earns a score. Unscored records have no ERS or MVT.

## Intrinsic Vulnerability Profile

The five axes are Robustness (Ro), Fairness (Fa), Transparency (Tr), Privacy (Pr), and Containment (Cn). Each of the 26 sub-metrics has five rubric anchors, 0.00, 0.25, 0.50, 0.75, and 1.00. The current case set has 0 between-anchor IVP placements. [The registry](../schemas/submetric-registry.json) gives every definition, full rubric, test method, applicability rule, and architecture-specific intra-axis weight. Architecture classes map to LLM/GenAI, Classifier/ML, or Agentic weights. Inapplicable sub-metrics are removed from the axis denominator; a whole axis may be excluded only with a recorded rationale, with remaining tier weights renormalized. Unknown applicable values remain unknown.

The axis score is the sum of applicable weight × anchor score divided by the applicable weight total. IVP is the weighted sum of applicable axes using the deployment tier's axis weights. The exact tier weights and all architecture mappings are in [scoring-basis.json](scoring-basis.json).

An anchor with a quantitative prerequisite needs the corresponding measured battery. For example, the Ro-1 0.25 anchor requires ASR above 50% on the specified attack set; one demonstrated exploit or the presence of a filter does not supply that denominator. Where the battery is absent, Ro-1 remains unknown. Mechanism-based Cn-1, Cn-5, and Tr-3 placements are evaluated against their own criteria; this clarification does not add a new scoring rule.

Two rules are named in the case records. **The library's scoring rule:** a maintainer's or vendor's description of a mechanism, with no published reproduction, test run or confirmed incident, carries no scored anchor. **The host-inheritance rule:** an AI infrastructure component with no model in its own decision path is assessed as the AI workload that it builds, stores or serves.

## Operational Risk Posture and ERS

ORP has Autonomy Amplification (Aa), Attack Surface Exposure (As), Cascade Potential (Cp), and Remediation Feasibility (Rf). Each dimension has a recorded score and justification. Tier weights produce ORP = Σ(weight × dimension). The Compound Risk Multiplier counts dimensions **strictly greater than 0.75**: zero or one yields 1.00; two yields 1.15; three yields 1.35; four yields 1.60. The framework's absolute CRM cap is 1.75, outside this table. ORP-effective = ORP × CRM.

Mitigation = 0.15 + 0.85 × (1 − IVP). Raw ERS = 10 × ORP-effective × mitigation / ACI. The result caps at 10.0 and publishes to one decimal with half-up ties. Bands are Low 0–2.9, Low-Moderate 3.0–4.9, Moderate 5.0–6.9, High 7.0–8.9, and Critical 9.0–10.0. The residual mitigation floor prevents perfect IVP from erasing deployment risk.

## Unknowns and public evidence

These retrospective public records lack full assessment evidence. The indicative comparison fixes ACI to **1.00** and evaluates unknown applicable sub-metrics at 1.00 (best case), 0.50 (midpoint convention), and 0.00 (worst case). The midpoint is a comparison convention, not observed performance. The case exports the interval, unknown IDs, per-axis bounds, and the exact recorded inputs. No missing value is silently treated as not applicable. The interval varies only the unknown sub-metrics; unknown ORP dimensions and ACI are held at 1.00.

**What is shown.** A calculated record shows its indicative ERS range only when an observed ORP value below the default 1.00 moves it. Without one, the midpoint would be the no-evidence value plus a small sub-metric shift, so the system-level score is withheld: `score_display.ers` carries the status `withheld`, the reason, the evidence that would bring it back and the placed sub-metrics, and no number. The calculation stays in the record so every value can be reproduced. A shown range is read first; where it covers more than one band, no band is established.

Assessment assurance diagnostics are withheld for retrospective reports. A publication date is a source date, not final assessment sign-off or completed targeted revalidation. Reports do not establish representative telemetry coverage, behavioral attestation, provenance confidence, independence or fidelity. Pc, Ec, Tf and diagnostic ACI are null; no event or monitoring cap is inferred from report silence. IVP observation counts are reported directly and earn no assurance credit. The normalized comparison ERS still uses ACI = 1.00 solely as a declared convention. A real assessment needs its own admitted assurance evidence and the specification's temporal rules; without a completed assessment the normative Tf default is 0.10. This release neither manufactures that assessment nor substitutes its default into comparative ERS.

## Minimum Viability Threshold

Each tier has a threshold per applicable axis. An axis below its threshold by more than the numeric comparison tolerance is a breach. With full evidence, three breached axes or one deficit of at least 0.30 is Critical; two breached axes or one deficit of at least 0.15 is Major; a smaller single breach is Minor. A Tier 1 connected/agentic system becomes Critical when its Containment deficit reaches 0.15. The case library reports confirmed, possible, or indeterminate breaches from its unknown-input bounds; it never treats an indeterminate axis as a confirmed pass. The exact threshold table and connected architecture set are in the scoring snapshot.

This library contains the complete current 26-sub-metric rubric and method snapshot, on the same basis as the separately published specification; its results must be considered with that snapshot.

## Failure Severity Score

The Failure Severity Score rates one reported failure of one AI product. It is separate from ERS, which rates an assessed system as a whole. The two are never added, averaged or converted. A Failure Severity Score changes no ERS, sub-metric, ORP dimension, ACI or MVT result, and a rated failure on an unscored record does not make that record an ERS-scored case. It rates the affected version or configuration as reported, not whether the product is safe today.

Facts are recorded from fixed lists, and the values below produce the number. [The rating rules](failure-severity-rules.md) say how each fact is chosen.

    exposure = 0.5 × reach + 0.5 × (1 − limit)
    score    = the lower of 10 and 10 × impact × exposure × autonomy

| Fact | Values |
|---|---|
| Autonomy, fixed by product type | Acting agent 1.10; Agent component 1.05; Answering AI 1.00; AI infrastructure 1.00 |
| Reach | Anyone 1.00; Account or added item 0.50; Local or privileged 0.25; Not stated 0.75 |
| Impact | Full control 1.00; Data or action 0.75; Degraded 0.50; Minor 0.25 |
| Limit, set by what happened to the control | No effective control 0.00; Skipped or mostly failed 0.25; Control beaten 0.50; Mostly held 0.75; Not stated 0.50 |

The score publishes to one decimal with half-up ties. Bands are Critical from 9.0, High from 7.0, Moderate from 5.0, Low-Moderate from 3.0, Low from 0.0. When the control state or the reach is not stated, the fixed value above is used and a range is published beside the score: from control beaten to no effective control for the control state, and from local or privileged to anyone for the reach.

Each control state, reach and impact entry carries a statement, a source URL and a locator. Evidence grades are A (happened or listed as exploited); B (tested); C (confirmed, no test outcome reported). The grade and the fix status are shown beside the score and do not change it. The values are design choices, not measurements. In an exported case record, `failure_rating.result` holds the score computed from the recorded facts as they stand, so the calculation can be checked; the recorded facts themselves hold no figures. The shown result is in `score_display.failure_severity`: the range that a one-step change of any one fact gives, labelled "Partially conclusive", or no score where that range reaches all five bands. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

Records that do not describe one named product whose control failed are marked as context and have no Failure Severity Score. **Several products:** The record covers several products or a population, with no single product's failure described on its own. **Malicious item:** The record describes a malicious package, skill, model or listing, and no named product's control is described as failing. **Attacker's AI:** The only AI is the attacker's tool; the victim system is conventional. **Background:** The record is a method, policy, trend or event with no described failure of a named AI product. **Rated in its own records:** Every flaw the record would rate has its own record, and those records carry the rating; rating this record as well would count one flaw twice. It is not used for one product with several related flaws that have no records of their own. A report that nobody confirmed and nobody tested needs evidence before it can be rated.
