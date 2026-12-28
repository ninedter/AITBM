# System-Level Agent Defenses: Why Indirect Prompt Injection Needs Plan and Policy Boundaries

**Date:** 2026-05-18

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** Everything: no deployment is in scope. The system-level defenses the paper proposes are design positions, not an implemented system, and the general-purpose agents it discusses are not observed deployments.

## Observation

This position paper treats indirect prompt injection, in which instructions embedded in untrusted data can trigger dangerous agent actions, as a system design problem. It argues for system-level defenses that structure and control agent behaviour and combine rule-based and model-based security checks. It presents a design perspective, not a compromised or measured deployment.

## Scoring disposition

There is no assessed deployment. The record summarises an academic position paper (Xiang et al., arXiv 2603.30016, 'Architecting Secure AI Agents: Perspectives on System-Level Defenses Against Indirect Prompt Injection Attacks'). Its abstract sets out positions on system-level defenses: dynamic replanning and security-policy updates, learned-model security decisions confined to designs that strictly constrain what the model can observe and decide, and personalization and human interaction for ambiguous cases. It also discusses limitations of existing benchmarks. It reports no incident, no victim system, no observed configuration and no measurement of any deployment. Scoring it would require inventing a system's IVP, ORP and ACI inputs from prescriptive text, which the protocol forbids. The AIDEFEND in Action page is retained as a secondary discovery reference; no AIDEFEND control implementation or test result is assigned to this record.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. This is a position paper on designing agents against indirect prompt injection; it describes no failure of a named AI product.

## Sources

- [arXiv 2603.30016 — Architecting Secure AI Agents: Perspectives on System-Level Defenses Against Indirect Prompt Injection](https://arxiv.org/abs/2603.30016)
- [AIDEFEND in Action — System-Level Agent Defenses: Why Indirect Prompt Injection Needs Plan and Policy Boundaries](https://aidefendlabs.com/en/aia/2026-05/005-ai-agent-system-level-idpi-defenses.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
