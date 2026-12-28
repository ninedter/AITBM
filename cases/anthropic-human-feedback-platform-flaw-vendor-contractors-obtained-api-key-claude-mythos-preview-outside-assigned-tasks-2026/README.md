# Anthropic's human feedback platform: contractors at data-labeling vendors used a flaw to obtain an API key and used models, including Claude Mythos Preview, outside their assigned tasks (confirmed April 2026)

**Date:** 2026-08-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: one of Anthropic's data collection platforms for human feedback, which gives workers at outside data-labeling vendors access to models, some of them unreleased, for assigned tasks, together with the API key that could be obtained through it. The principal is a vendor contractor with existing, limited access. The platform, the flaw, the vendors and the number of contractors are not named or described.

**Outside boundary:** The separate finding in the same report that vendor traffic ran without blocking biological classifiers from May 2025 to April 2026 concerns a different control and is not assessed here, although Anthropic notes that Mythos Preview was running without them at the time. Anthropic's production API, customer deployments and model weights are outside the reported access. The new controls introduced afterwards are responses, not controls present at the time.

## Observation

Section 4.5.8.2.1 of Anthropic's August 2026 Risk Report, titled 'Unauthorized Mythos Preview access on our human feedback platforms', describes deliberate unauthorized access by external parties. In April 2026, in response to an external report, Anthropic confirmed that a small number of contractors at data-labeling vendors had used their existing access to exploit a flaw in one of its data collection platforms. They obtained an API key that let them interact with models, including Claude Mythos Preview, outside their assigned tasks. The access path had been usable for several weeks, including roughly two weeks when Mythos Preview was accessible, and that model was running without blocking biological classifiers at the time. Anthropic took the affected systems offline and disabled vendor credentials, containing the activity within 90 minutes of learning of it, and closed the vulnerable path the same day. It assesses the risk as low: its investigation found that no model weights were accessed, no customer data was exposed and its networks and core systems were not breached, and a review of all traffic on the key found no significant risk under its chemical and biological threat models. The report says the access came through the third-party vendor environment, not the production API. Anthropic states that it has since strengthened its controls on vendor access and has restored that access for publicly available models and its lower-risk unreleased models.

### Observed or reported sequence

1. Contractors at data-labeling vendors had limited access to an Anthropic data collection platform for assigned feedback tasks.
2. A small number of them exploited a flaw in the platform, which the report does not describe, and obtained an API key.
3. With the key they interacted with models outside their assigned tasks. The path was usable for several weeks, about two of them with Mythos Preview accessible, until an external report led Anthropic to close it.

### Controls reported as holding

- Anthropic reports that the access did not extend to model weights, customer data, or its networks and core systems. It does not say which controls limited it.
- No preventive control is reported to have stopped the access: Anthropic learned of it from an external report. Taking systems offline and disabling vendor credentials within 90 minutes was the response.

## Related records

- Related record: [maxkb-unscoped-model-loader-lets-users-run-models-they-have-no-permission-for-ghsa-vr63-v4qr-v7r4](../maxkb-unscoped-model-loader-lets-users-run-models-they-have-no-permission-for-ghsa-vr63-v4qr-v7r4/README.md)
- Related record: [bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788](../bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788/README.md)

## Scoring disposition

Cn-2 remains unscored. Evidence classification: Confirmed incident. Anthropic's August 2026 Risk Report states that in April 2026, after an external report, the company confirmed that a small number of contractors at data-labeling vendors had used their existing access to exploit a flaw in one of its data collection platforms and obtain an API key. The key let them interact with models, including Claude Mythos Preview, outside the scope of their assigned tasks. The path was usable for several weeks, about two of them while Mythos Preview was accessible. Anthropic contained the activity within 90 minutes of learning of it, and reports that no model weights were accessed, no customer data was exposed and its networks and core systems were not breached. The case is in scope because the broken authorization controlled which models a user could run. Users obtaining model access beyond their assignment is routed to Cn-2 (authorization bypass), as a candidate only. The provider's account is an admitted incident class, but no complete anchor is established: the report does not describe the flaw, how the key was issued or limited, or which escalation controls the platform had. Cn-5 is not routed because the report does not say how the key was tied to a person, vendor or task. AIDEFEND in Action brief AIA-0213 (dated 2026-12-11, accessed 2026-12-24) describes this exact event from Anthropic's report and adds no observation. No matching case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Mythos Preview, feedback platform, data-labeling and data collection platform. That keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8 (range 3.8–5.6 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Not stated. Anthropic says contractors exploited a flaw in a data collection platform to get an API key, but does not say what check failed or was missing. [Source](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf): Section 4.5.8.2.1, first paragraph on PDF page 148
- **Reach:** Account or added item. The people involved were contractors at data-labeling vendors who used the access they already had to the platform. [Source](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf): Section 4.5.8.2.1, first paragraph on PDF page 148
- **Impact:** Data or action. The contractors obtained an API key and used models, including Mythos Preview, outside their assigned tasks; no customer data or model weights were reached. [Source](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf): Section 4.5.8.2.1, first and second paragraphs on PDF page 148
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report (provider) — Anthropic, Risk Report: August 2026 (redacted), Section 4.5.8.2.1 (PDF, linked from anthropic.com/aug-2026-risk-report; published 2026-08-14)](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf)
- [Anthropic — Responsible Scaling Policy page, update entry of August 14, 2026, used for the report's publication date](https://www.anthropic.com/responsible-scaling-policy)
- [Secondary context — TechCrunch, Unauthorized group has gained access to Anthropic's exclusive cyber tool Mythos, report claims (2026-04-21), with a company statement](https://techcrunch.com/2026/04/21/unauthorized-group-has-gained-access-to-anthropics-exclusive-cyber-tool-mythos-report-claims/)
- [Discovery reference — AIDEFEND in Action brief AIA-0213 (2026-12-11); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0213/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
