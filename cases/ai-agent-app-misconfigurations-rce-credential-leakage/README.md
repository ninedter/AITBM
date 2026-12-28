# AI App Misconfigurations: Public Agent Endpoints as RCE and Credential-Leak Paths

**Date:** 2026-05-15

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No aggregate deployment is assigned for scoring. The cited Microsoft report covers separate MCP server, Mage AI, kagent and AutoGen Studio configurations.

**Outside boundary:** The configurations are distinct, no single victim is identified, and the observed Mage exploitation is not evidence about MCP, kagent or AutoGen Studio. No assessment assurance is inferred.

## Observation

Microsoft reported distinct exposures: unauthenticated MCP tool access; an actively exploited Mage AI Kubernetes default with a public shell and privileged service account (Microsoft says authentication is now enabled by default); and conditional kagent and AutoGen Studio exposure paths. These are separate configurations.

## Scoring disposition

This record combines distinct MCP, Mage AI, kagent and AutoGen Studio configurations. Their exposure defaults and observed effects cannot be scored as one system. A Mage-only child could be evaluated from the reported active exploitation after a complete boundary, rubric and ORP review.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. Microsoft says the official Helm chart's default install exposed Mage AI to the internet with no authentication enabled, and that after its report authentication is now enabled by default. [Source](https://www.microsoft.com/en-us/security/blog/2026/05/14/configuration-becomes-vulnerability-exploitable-misconfigurations-ai-apps/): Section 'Mage AI': 'with no authentication enabled' and 'authentication is now enabled by default'
- **Reach:** Anyone. The default installation exposed the application through an internet-facing load balancer on port 6789 with no authentication, so anyone on the internet could reach the shell function. [Source](https://www.microsoft.com/en-us/security/blog/2026/05/14/configuration-becomes-vulnerability-exploitable-misconfigurations-ai-apps/): Section 'Mage AI', first paragraph
- **Impact:** Full control. The exposed web UI ran shell commands, giving arbitrary code execution with a service account that effectively had cluster-admin rights; Microsoft saw this default setup actively exploited. [Source](https://www.microsoft.com/en-us/security/blog/2026/05/14/configuration-becomes-vulnerability-exploitable-misconfigurations-ai-apps/): Section 'Mage AI', first paragraph and Figure 1
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Primary source — When configuration becomes a vulnerability: Exploitable misconfigurations in AI apps (2026-05-14)](https://www.microsoft.com/en-us/security/blog/2026/05/14/configuration-becomes-vulnerability-exploitable-misconfigurations-ai-apps/)
- [AIDEFEND in Action — AI App Misconfigurations: Public Agent Endpoints as RCE and Credential-Leak Paths](https://aidefendlabs.com/en/aia/2026-05/004-ai-agent-app-misconfigurations-rce-credential-leakage.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
