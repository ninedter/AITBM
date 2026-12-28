# Entra Agent ID Administrator Scope Gap: Agent Roles Reaching Service Principals

**Date:** 2026-04-29

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** No AI deployment is scored. The demonstrated pre-fix boundary is Agent ID Administrator permission over non-agent service-principal ownership.

**Outside boundary:** The source does not show AI-agent execution, a victim intrusion or current vulnerability after the confirmed fix, and it gives no assessment assurance.

## Observation

Silverfort demonstrated that a test user assigned Agent ID Administrator could take ownership of a non-agent service principal, add credentials and sign in. Microsoft confirmed the pre-fix behavior and fully rolled out a fix by April 9, 2026. The report does not establish a victim intrusion or an AI agent performing the takeover.

## Scoring disposition

The demonstrated principal is a test user with an agent-administration role and the target is a non-agent service principal. This is a real pre-fix identity-plane scope flaw, but the source does not show an AI agent or AI workload crossing the boundary. It therefore remains related context without an IVP score.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. A role meant for managing agent identities could also take ownership of service principals that do not belong to agents. [Source](https://www.silverfort.com/blog/agent-id-administrator-scope-overreach-service-principal-takeover-in-entra-id/): Agent ID Administrator scope overreach; Microsoft response and fix timeline
- **Reach:** Local or privileged. The test user needed the Agent ID Administrator role, which is a privileged directory role. [Source](https://www.silverfort.com/blog/agent-id-administrator-scope-overreach-service-principal-takeover-in-entra-id/): Agent ID Administrator scope overreach; Microsoft response and fix timeline
- **Impact:** Data or action. In Silverfort's demonstration, a test user with the Agent ID Administrator role took ownership of a non-agent service principal, added a credential and signed in with it. [Source](https://www.silverfort.com/blog/agent-id-administrator-scope-overreach-service-principal-takeover-in-entra-id/): Section 'Demo recording': 'Demo: A test user with Agent ID Administrator takes over a privileged non-agent service principal ... then signs in with the new credentials'.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — Entra Agent ID Administrator Scope Gap: Agent Roles Reaching Service Principals (published 2026-04-29)](https://aidefendlabs.com/en/aia/2026-04/017-entra-agent-id-admin-service-principal-takeover.html)
- [Primary source — Noa Ariel, Silverfort: Agent ID Administrator scope overreach: Service Principal takeover in Entra ID (2026-04-23)](https://www.silverfort.com/blog/agent-id-administrator-scope-overreach-service-principal-takeover-in-entra-id/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
