# Implementation Roadmap

Phase 1: Foundation (Months 1–3)

Publish IVP test battery specifications for Transformer LLMs, traditional ML classifiers, and agentic systems. Establish public baseline reference repository with 10+ models per architecture. Release open-source AITBM Scoring Calculator. Publish initial JPGR covering US, EU, UK, India, Brazil, and 5 additional jurisdictions. Publish Architecture Classification Decision Tree validator tool.

Phase 2: Validation (Months 4–6)

Conduct pilot assessments with 5+ organizations across tiers. Implement a proof of concept for monitoring under the BBD Protocol with cold-start protocol. Cross-validate ERS against the latest official releases of OWASP AIVSS and FIRST CVSS. Verify and record the versions used at the time of comparison. As of 27 December 2026, these are OWASP AIVSS v1.0 and FIRST CVSS v4.0. On 24 December 2026, the roadmap still named AIVSS v0.8 after v1.0 was published.

Inter-Rater Reliability Study: Multiple assessors independently score the same systems across tiers; targets are inter-assessor ERS variance below 0.5 and weighted-kappa agreement of at least 0.75 per sub-metric before rubric freeze.

Validate CRM calibration against MITRE ATLAS incident severity data. Validate α = 0.15 residual risk floor via sensitivity analysis.

Phase 3: Expansion (Months 7–12)

Develop industry-specific tier calibrations for healthcare, financial services, and critical infrastructure. Publish Lite Assessment pathway including Tier 2 Conditional. Integrate AIBOM Generator into ACI pipeline. Submit for OWASP community project consideration and begin NIST AI RMF / ISO 42001 alignment.

Rubric Refinement: Based on Phase 2 IRR results, refine sub-metric rubrics below target thresholds.

Sub-Metric Coverage Review: Evaluate candidate extensions surfaced by current agentic risk research without disturbing the validated Finbot anchor. Execution-autonomy gating is implemented as Cn-6 — Current. Resource and execution-loop containment is implemented as Cn-7 — Current. Cross-layer cascade amplification is modeled by graph-derived Cascade Potential — Current. Behavioral evidence staleness is modeled by the Behavioral Attestation Window — Current. Untrusted-context isolation is implemented as Cn-8 — Current. Self-modification and persistent-state containment is implemented as Cn-9 — Current. Supply-chain artifact admission integrity is implemented as Ro-5 — Current. Runtime memory and retrieval-context poisoning resistance is scored under Ro-4 (content integrity). Sub-metric identity, weights, and applicability are governed by the machine-readable sub-metric registry with a proposed, piloted, current, and retired candidate lifecycle — Current.

Weight Validation: Based on pilot data, validate or adjust architecture-specific weights with statistical justification.

Expand JPGR to 20+ jurisdictions including APAC, Middle East, and Africa.
