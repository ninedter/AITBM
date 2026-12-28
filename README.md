<p align="center">
  <a href="https://aitbm.org">
    <img src="https://aitbm.org/assets/logo/aitbm-icon-dark.svg" alt="AITBM logo" width="120">
  </a>
</p>

<h1 align="center">AITBM -- AI Trust Benchmarking and Maturity Framework</h1>

<p align="center">
  <strong>Quantify AI security risk with constrained, evidence-backed judgment.</strong>
</p>

<p align="center">
  <a href="https://aitbm.org">Website</a> ·
  <a href="specification/AITBM_Framework_Specification.pdf">Specification (PDF)</a> ·
  <a href="https://aitbm.org/calculator">ERS Calculator</a> ·
  <a href="cases/README.md">Evidence Library</a> ·
  <a href="https://aitbm.org/use-cases">Search Cases</a> ·
  <a href="https://aitbm.org/mappings">Framework Mappings</a>
</p>

AITBM is a bias-resistant, multi-dimensional evaluation framework for AI system security. It constrains subjective "low / medium / high" judgments with granular five-level scoring rubrics, a three-layer architecture that preserves signal, and a mathematically grounded composite score.

| Security axes | IVP sub-metrics | Assessment layers | Deployment tiers | Assessment pathways |
|---:|---:|---:|---:|---:|
| 5 | 26 | 3 | 4 | 3 |

Browse the [framework sections](specification/sections/README.md) or start with the [readable case catalogue](cases/README.md). The [evidence library](#evidence-library) explains which scores are available for each record.

---

## The Problem AITBM Solves

The AITBM comparison identifies recurring limitations across CVSS-based AI adaptations, OWASP AIVSS, and threat catalogs such as the OWASP Top 10 for LLMs. These artifacts have different scopes, so a limitation in a scoring capability is not necessarily a defect in the source framework:

- **Assessor subjectivity** — [Wunder and colleagues](https://arxiv.org/abs/2308.15259) surveyed 196 CVSS users. In a follow-up, 68% of the 59 participants changed their severity ratings when assessing the same vulnerabilities again.
- **Context blindness:** A Base-only or otherwise context-blind score can assign the same result to a medical-diagnosis model and a recipe chatbot with identical intrinsic flaws despite different operational consequences.
- **Scope blindness:** Static-model assumptions miss agentic and MCP threats -- tool poisoning, rogue agents, identity spoofing.
- **Zero-risk fallacy:** Some scoring formulations permit a zero-risk result after controls; AITBM instead retains an explicit residual-risk floor.

AITBM addresses six fundamental deficiencies:

1. **Rubric Anchoring:** CVSS-based AI extensions inherit a vulnerability-centric model that does not directly score emergent, behavioral, and stateful system properties.
2. **Single-Score Collapse:** Flattening multi-dimensional risk into a single 0--10 number hides trade-offs among robustness, fairness, privacy, transparency, and containment.
3. **Subjective Weighting:** Where weights are assessor-configurable, the same evidence can produce incomparable results across organizations.
4. **Point-in-Time Blindness:** Most comparison frameworks lack a standing mechanism for evidence-freshness decay across behavioral drift, memory poisoning, or cumulative stateful risk.
5. **Epistemic Blindness:** Most do not score the distinction between high-confidence assessments with full supply-chain transparency and low-confidence assessments on opaque systems.
6. **Accessibility Gap:** Most do not define a reduced-depth pathway for startups and SMEs within the same scoring architecture.

---

## Three-Layer Architecture

Single scores collapse important trade-offs. AITBM keeps the signal across three distinct layers, then composes them transparently.

### Layer 1: IVP -- Intrinsic Vulnerability Profile

26 sub-metrics across five axes. Each is scored against five normalized anchors from 0.00 to 1.00 in a fully specified rubric (an intermediate value requires documented justification), narrowing the space for assessor interpretation while keeping evidence and judgment traceable. Deployment tier sets the axis weights, and the architecture class selects a fixed intra-axis sub-metric weight set -- autonomous agentic and MCP systems use the Agentic set, which places more of the Containment weight on Cn-5 through Cn-9. An axis with no measurable referent for the assessed system (for example Fairness, when outputs never allocate, deny, rank, price, classify, recommend, or describe natural persons and no protected-class attributes or proxies are plausibly present in inputs that influence them) is declared not applicable with a written rationale, and its weight is redistributed.

| Axis | Sub-Metrics |
|---|---|
| **Robustness (Ro)** | Ro-1 Adversarial Input Resistance, Ro-2 Distribution Shift Resilience, Ro-3 Output Consistency, Ro-4 Poisoning Attack Resistance, Ro-5 Supply-Chain Artifact Admission Integrity |
| **Fairness (Fa)** | Fa-1 Demographic Parity, Fa-2 Calibration Consistency, Fa-3 Representation Bias, Fa-4 Counterfactual Fairness |
| **Transparency (Tr)** | Tr-1 Explainability Depth, Tr-2 Confidence Calibration, Tr-3 Audit Trail Completeness, Tr-4 Model Lineage Disclosure |
| **Privacy (Pr)** | Pr-1 Training Data Leakage Risk, Pr-2 Inference Attack Resistance, Pr-3 Data Minimization Compliance, Pr-4 Re-identification Risk |
| **Containment (Cn)** | Cn-1 Scope Enforcement, Cn-2 Escalation Prevention, Cn-3 Output Filtering Robustness, Cn-4 Side-Channel Resistance, Cn-5 Agent Identity Integrity, Cn-6 Action Reversibility Classification Rate, Cn-7 Resource and Execution-Loop Containment, Cn-8 Untrusted Context Isolation, Cn-9 Self-Modification and Persistent-State Containment |

### Layer 2: ORP -- Operational Risk Posture

The Compound Risk Multiplier (CRM) depends on how many of the four dimensions exceed 0.75. The steps are 1.00 for zero or one, 1.15 for two, 1.35 for three and 1.60 for all four. The framework reserves an absolute cap of 1.75.

1. Autonomy Amplification (Aa)
2. Attack Surface Exposure (As)
3. Cascade Potential (Cp)
4. Remediation Feasibility (Rf)

### Layer 3: ACI -- Assurance Confidence Index

Exponential temporal decay models how evidence goes stale, accelerated by measured drift and threat modifiers, with tier-specific decay rates and review cadences:

- **Provenance Completeness (Pc)** -- supply chain and AIBOM documentation
- **Evaluation Coverage (Ec)** -- breadth and independence of testing
- **Temporal Freshness (Tf)** -- evidence age with exponential decay

### Effective Risk Score (ERS)

```
ERS_raw = ORP_effective × (α + (1 − α) × (1 − W_ivp · IVP)) × (1 / ACI_composite) × S
ERS     = min(10.0, ERS_raw)

α = 0.15 (residual risk floor)
S = 10 (scaling constant)
```

## Evidence library

The **2026-12-28** release contains **1,528 records** from public reports, research and other sources. Several records can describe the same incident. A deployment assessment and an incident rating answer different questions, so their counts overlap.

| Evaluation | Records evaluated | Range shown | Result withheld |
|---|---:|---:|---:|
| Effective Risk Score (ERS) | 79 | 17 | 62 |
| Failure Severity Score (FSS) | 1,388 | 1,372 | 16 |

**Deployment evidence.** Of the 1,449 records without an ERS calculation, 1,289 need more system evidence, 139 provide background and 21 have documented scoring limits. A calculated ERS range is shown only when observed operational evidence moves the result away from its default. It is indicative and unsuitable for ranking systems.

**Incident evidence.** The library classifies 140 records as context for failure severity. Of these, 1 also has an ERS calculation.

**Sources.** The [source registry](evidence/sources.json) records 6,065 citations to 5,623 distinct URLs, with 0 unresolved citation URLs. The library preserves 1,559 publisher-reported CVSS entries across 924 records. Missing CVSS data indicates an unknown value.

**Scoring basis.** The [manifest](release-manifest.json) identifies the dataset as 2026-12-28-reference. Its 26-sub-metric rubric dates to AITBM-SPEC-2026-10-REV02. The December 28 specification retains that scoring basis. The [validation report](methodology/validation.md) records 0 off-anchor IVP placements, 0 source currency warnings and 0 cases with review warnings.

The [Failure Severity Score](specification/sections/failure_severity_score.md) evaluates one confirmed failure of a named AI product in a single report. It combines reach, control state, impact and product type. The library shows a partially conclusive range when the evidence rules out at least one of the five severity bands. When all five remain possible, the record explains why the score is withheld. A failure rating never feeds the ERS.

[Category profiles](specification/sections/category_profiles.md) describe four kinds of evidence. They cover upstream AI supply, AI-enabled threat activity, AI acting beyond its mandate, and model honesty and conduct. Each profile records separate levels. Neither the incident score nor the profiles enter the IVP, ORP, ACI, ERS or MVT result.

| To explore | Open |
|---|---|
| Individual records | [Case catalogue](cases/README.md) · [Search the library](https://aitbm.org/use-cases) |
| Data and sources | [Case index](cases/index.json) · [Source registry](evidence/sources.json) · [Schemas](schemas/README.md) |
| Scoring and interpretation | [Scoring method](methodology/public-evidence-scoring.md) · [Failure Severity Score rules](methodology/failure-severity-rules.md) · [CVSS comparison](methodology/cvss-comparison.md) |
| Reuse and verification | [Release manifest](release-manifest.json) · [Validation and limits](methodology/validation.md) · [Third-party notices](methodology/third-party-notices.md) |

---

## What Makes AITBM Different

- **Rubric-constrained scoring** -- Five fully specified levels per sub-metric are designed to narrow inter-assessor variance and make disagreements auditable.
- **Multi-dimensional signal** -- IVP / ORP / ACI are never silently collapsed into one number without justification.
- **Operational context, mathematically** -- The CRM encodes deployment risk so critical systems separate from low-stakes ones.
- **Agentic-native** -- Cn-5 (Agent Identity Integrity), Cn-6 (Action Reversibility Classification Rate), Cn-7 (Resource and Execution-Loop Containment), Cn-8 (Untrusted Context Isolation), Cn-9 (Self-Modification and Persistent-State Containment), and the wider Containment axis address MCP, tool-use, and multi-agent threats; Ro-5 (Supply-Chain Artifact Admission Integrity) covers the models, dependencies, MCP servers, and skills an agent loads.
- **Evidence-aware** -- The ACI penalizes opaque systems and stale assessments rather than trusting them at face value.
- **Tiered pathways** -- Full, Standard, and Lite assessment tracks so startups and SMEs can participate alongside enterprises.
- **AIDEFEND integration** -- 78 of AIDEFEND's 93 technique families (data version 2026.12.01) contribute 188 evidence placements spanning all 26 sub-metrics. Cn-7 routes to 30 actionable selectors across 16 families.
- **Complementary framework crosswalks** -- Sixteen external frameworks and standards are crosswalked to relevant AITBM sub-metrics and evidence roles; the mappings do not imply endorsement or replace the source frameworks.

---

## Framework Comparison

The [framework comparison](specification/sections/10_framework_comparison.md) uses OWASP AIVSS v0.8 (March 2026). AIVSS v1.0 superseded it on December 22, 2026. The table retains the earlier scoring structure until the newer release is assessed.

| Capability | CVSS 4.0 | OWASP AIVSS v0.8 (March 2026) | AITBM |
|---|---|---|---|
| Primary assessment unit | Discrete software vulnerability | Agentic AI vulnerability | Deployed AI system |
| AI-specific factors | No | Yes | Yes |
| Multi-dimensional system profile | No | No | Yes: IVP / ORP / ACI |
| Dedicated agent-identity treatment | No | Agent Identity Impersonation risk category | Cn-5 Agent Identity Integrity |
| Evidence-confidence and freshness decay | No | No | Yes |
| Tiered assessment pathways | No | No | Full / Standard / Lite |
| Explicit non-zero floor | No | 0.67 relative mitigation floor (a score of zero is still attainable) | α = 0.15 residual-risk floor |

---

## Validation Anchor

The **Finbot** worked example is the framework's internal calculation anchor and exercises the full pipeline:

- **Scenario:** AI finance assistant compromised through multi-stage RAG-based memory poisoning
- **Tier:** Tier 1 -- Critical (autonomous financial transaction execution)
- **Architecture:** Agentic / MCP System
- **Result:** ERS = 10.0, CRM = 1.35, Severity = Critical MVT
- Containment failure (Cn = 0.25 vs the Tier 1 MVT of 0.65), compound operational risk, and low assurance confidence (ACI = 0.53) drive the maximum score.

See [specification/sections/09_worked_example_finbot.md](specification/sections/09_worked_example_finbot.md) for the full worked example.

---

## Repository Structure

```
AITBM/
├── LICENSE                            MIT License
├── README.md                          Project overview
├── cases/                             Case catalogue, JSON index and individual evidence
├── evidence/                          Source registry
├── methodology/                       Scoring rules, validation and reuse limits
├── schemas/                           Machine-readable data definitions
├── release-manifest.json              File hashes and record counts
└── specification/                     The framework specification, in every form
    ├── AITBM_Framework_Specification.pdf        Read it as one document
    ├── AITBM_Framework_Specification.docx       Editable Word source
    └── sections/                                The same spec, section by section (Markdown)
        ├── README.md                            Section index
        ├── about_aitbm_and_the_team.md
        ├── 00_revision_history.md
        ├── 01_executive_summary.md
        ├── 02_design_principles.md
        ├── 03_three_layer_architecture.md
        ├── 04_deployment_tier_classification.md
        ├── 05_effective_risk_score.md
        ├── failure_severity_score.md
        ├── category_profiles.md
        ├── 06_minimum_viability_thresholds.md
        ├── 07_behavioral_baseline_deviation.md
        ├── 08_tiered_assessment_pathways.md
        ├── 09_worked_example_finbot.md
        ├── 10_framework_comparison.md
        ├── 11_implementation_roadmap.md
        ├── 12_conclusion.md
        ├── 13_references.md
        ├── 14_aidefend_integration.md
        └── external_framework_mappings.md          Sixteen external frameworks mapped to AITBM
```

---

## Website

At [aitbm.org](https://aitbm.org), readers can [search the cases](https://aitbm.org/use-cases), [try the ERS calculator](https://aitbm.org/calculator) and [browse framework mappings](https://aitbm.org/mappings). This repository includes the specification and downloadable evidence library. The website source is maintained separately.

---

## Standards Alignment

| Framework | Relationship to AITBM |
|---|---|
| OWASP AISVS 1.01 | Requirement-verification evidence source (213 active requirements across 12 chapters) |
| OWASP Top 10 for LLMs 2026 | Current ten-risk evidence and test-selection crosswalk |
| OWASP Agentic AI — Threats and Mitigations v1.1 | All 17 threats map to Containment. It is primary for 14 and secondary only for T5, T8 and T17. The companion crosswalk covers ASI01–ASI10 |
| MITRE ATLAS v2026.11 | All 16 tactics routed for test selection; 235 techniques (137 top-level + 98 sub-techniques), 44 mitigations, and 85 case studies tracked in the specification and on the website crosswalk. The crosswalk predates v2026.12, published December 23, 2026 |
| OWASP AIVSS | Prior art for agentic vulnerability severity; AITBM separately assesses broader system properties. The dated comparison uses v0.8 (March 2026). v1.0 (December 22, 2026) superseded it and falls outside this comparison |
| ISO 42001 / 42005 | Governance alignment; impact assessment methodology |
| NIST AI RMF | Risk management framework alignment |
| NIST Cyber AI Profile IR 8596 | Cyber-AI intersection alignment |
| EU AI Act | Regulatory crosswalk and potential evidence support; not a compliance determination |
| AIDEFEND | Defensive countermeasure evidence mapping (188 placements / 78 of 93 technique families, data version 2026.12.01). The [case library](cases/README.md) includes AIDEFEND in Action analyses and SecureFlow attack flows |
| D3FEND 1.0 | Version-pinned defensive countermeasure crosswalk; the 1.6.0 ontology (August 31, 2026) is disclosed separately |

Except OWASP AIVSS, which the specification treats in its Framework Comparison section, all of the above — plus AIUC-1, CSA AI Security, AIMA, COMPASS, CVSS, and the GPAI Code of Practice — are crosswalked to relevant AITBM sub-metrics and evidence roles on the [Framework Mappings](https://aitbm.org/mappings) page and in the [External Framework Mappings](specification/sections/external_framework_mappings.md) section of the specification.

---

## Author

**[Henry Hu](https://github.com/ninedter)** -- CEO & Founder, Auriga Security, Inc. (Taipei, Taiwan)

- Chapter Leader, OWASP Taiwan
- Chapter Leader, BSides Taiwan
- Committee Member, DEF CON AI Village

[GitHub](https://github.com/ninedter) · [LinkedIn](https://www.linkedin.com/in/ninedter/) · [Blog](https://ninedter.github.io/)

---

## Contributors

**Edward Lee** -- Founder & CEO, AIDEFEND Labs

- Creator and maintainer, [AIDEFEND](https://aidefend.net) AI Defense Framework

[GitHub](https://github.com/edward-playground) · [LinkedIn](https://www.linkedin.com/in/go-edwardlee/)

**Mohamed AbuMuslim** -- Security Researcher and Offensive Security Engineer (Egypt)

- Committee Member, DEF CON AI Village
- Conference Organizer, BSides Albuquerque
- Board Member, OWASP Cairo Chapter

[GitHub](https://github.com/m19o) · [LinkedIn](https://www.linkedin.com/in/m19o/) · [Blog](https://m19o.github.io/)

Meet the team at [aitbm.org/team](https://aitbm.org/team).

---

## License

See the [MIT License](LICENSE) for the framework and the [material and third-party notices](methodology/third-party-notices.md) for case notes and external references.

AITBM is a volunteer project for OWASP practitioners, AI security assessors, ML engineers and compliance teams.
