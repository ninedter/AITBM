# Shadow AI and Enterprise Data Governance: What 22.4M Prompts Reveal

**Date:** 2026-06-24

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** None. The unit of analysis is an enterprise data-flow population — employee prompts and file uploads to AI tools observed in monitored enterprises, part of them through personal or unapproved accounts — not a deployed AI system with a definable boundary, architecture class or configuration.

**Outside boundary:** The four studies use different samples and measures, so their percentages must not be combined into one rate. Harmonic’s 71.2% ChatGPT share concerns detected sensitive exposure in its monitored sample; it is not a claim about ChatGPT’s intrinsic security or all enterprise AI use. Provider retention and training behavior, individual organizations and downstream incidents are unassessed.

## Observation

Harmonic reports 22,458,240 prompts and uploads across 665 AI tools in its 2025 monitored enterprise sample, with 579,113 detected sensitive-data instances. Six applications accounted for 92.6% of those instances; five data categories accounted for 74.6%. Cyberhaven separately reports personal-account use, while IBM reports AI access-control gaps among organizations reporting breaches of AI models or applications; these observations come from different populations. These figures describe data-governance exposure; none identifies one configured AI deployment for an AITBM score.

## Scoring disposition

There is no assessed AI deployment. The brief is a cross-vendor population study — Harmonic's telemetry over 22,458,240 prompts and uploads across 665 tools, plus separate Cyberhaven personal-account and IBM AI access-control findings — measuring how enterprise data flows into third-party AI tools through employee use, part of it through personal or unapproved accounts. The systems receiving the data (ChatGPT, Gemini, Claude, Copilot, Perplexity and 660 others) are not deployments the assessed organisation configures, and the brief supplies no evidence about any of their intrinsic security properties; it measures the volume and category of data sent to those tools. AITBM scores a specific system in a specific configuration, and 'shadow AI' is precisely the condition of there being no assessed configuration to score. Forcing an architecture class, tier, IVP or ORP onto a 665-tool population would fabricate a system that does not exist. The findings belong instead as evidence inputs to the assessment of the organisation's *governed* AI paths — chiefly Pr-3 (data minimisation), Cn-1 (scope enforcement at the egress boundary), Tr-3 (audit trail completeness), Cn-5 (account and workload identity) and the ORP Attack Surface dimension.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The reports measure employee data use across hundreds of AI tools and describe no failure of any single product.

## Sources

- [Harmonic Security, What 22 Million Enterprise AI Prompts Reveal About Shadow AI in 2025 (2026-01-15)](https://www.harmonic.security/resources/what-22-million-enterprise-ai-prompts-reveal-about-shadow-ai-in-2025)
- [Cyberhaven, 2026 AI Adoption & Risk Report, page 11](https://info.cyberhaven.com/hubfs/Webflow_Resources/Cyberhaven-AI-Risk-Report-2026.pdf)
- [Background reference — Verizon 2026 Data Breach Investigations Report (not used for case facts)](https://www.verizon.com/business/resources/T343/reports/2026-dbir-data-breach-investigations-report.pdf)
- [IBM, 2025 Cost of a Data Breach report findings on shadow AI (2025-07-30)](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications%2C-97-of-which-reported-lacking-proper-ai-access-controls)
- [AIDEFEND in Action editorial overview (discovery only)](https://aidefendlabs.com/en/aia/2026-06/006-shadow-ai-enterprise-data-governance.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
