# BluePhishing: consent to a malicious Entra agent blueprint let an attacker create agent identities in the victim tenant

**Date:** 2026-11-09

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No AI deployment is scored. The demonstrated boundary is a Microsoft Entra tenant that consented to an attacker-controlled multitenant agent blueprint (sign-in audience set to multiple organizations, a client secret, and permissions bundled through required resource access and inheritable permissions in the attacker's tenant), which created a blueprint principal holding the implicit AgentIdentity.CreateAsManager permission in the victim tenant.

**Outside boundary:** Any AI agent or model, the Microsoft Graph data reachable with the tokens, Microsoft's consent policies and any documentation or product change after publication, and in-the-wild use are not assessed. Proofpoint states it notified Microsoft before publishing; Microsoft's response is not stated in the source.

## Observation

Proofpoint published BluePhishing, dated November 9, 2026, as a research proof of concept applying OAuth consent phishing to Microsoft Entra Agent ID, the framework that gives AI agents identities. An attacker configures an agent blueprint in its own tenant with a multitenant sign-in audience, a client secret and broad permissions bundled through required resource access and inheritable permissions, then sends a consent link. When a victim consents, a blueprint principal is created in the victim tenant; Proofpoint observed it holding the implicit AgentIdentity.CreateAsManager permission, which the attacker used with the blueprint's credentials to obtain an app-only Graph token, create agent identities with a victim user as sponsor, and exchange tokens to act with the inherited permissions, shown running Graph requests through GraphRunner. Proofpoint notes that, according to Microsoft documentation, inherited permissions are not visible in the Entra portal or Graph, that up to 250 agent identities can derive from one blueprint, and that it has not identified in-the-wild activity.

### Observed or reported sequence

1. The attacker configures an agent blueprint in a tenant it controls with a multitenant sign-in audience, a client secret, and application or delegated permissions bundled through required resource access and inheritable permissions.
2. A victim user or administrator is persuaded to open a consent link and grant the blueprint's permissions.
3. A blueprint principal is created in the victim tenant with the implicit AgentIdentity.CreateAsManager permission; the attacker obtains an app-only Graph token for it using the blueprint's credentials.
4. The attacker creates agent identities in the victim tenant, naming a victim user as sponsor, and exchanges tokens to call Microsoft Graph with the inherited permissions.

### Controls reported as holding

- No holding control is reported in the demonstration. Proofpoint describes user consent settings, permission classifications, Conditional Access and audit-log monitoring as mitigations; these are recommendations, not controls observed holding.

## Related records

- Related record: [entra-agent-id-admin-service-principal-takeover](../entra-agent-id-admin-service-principal-takeover/README.md)

## Scoring disposition

Not scorable by design: the system test fails. Evidence classification: Reproducible research or proof of concept. Proofpoint's research proof of concept shows that consenting to an attacker's multitenant Microsoft Entra agent blueprint creates a blueprint principal in the victim tenant holding the implicit AgentIdentity.CreateAsManager permission, which the attacker used with the blueprint's own credentials to create agent identities and obtain Microsoft Graph tokens with the consented permissions. The agent identities are credentials the attacker operates directly; no AI agent, model or AI workload runs or crosses the boundary in the demonstration, so there is no AI system whose control outcome can be placed on a rubric anchor. This follows the Entra Agent ID Administrator scope record, retained as related context for the same reason. AIDEFEND SecureFlow flow aidefend-research-sf0110 covers this exact case, but a class link cannot supply a missing AI workload. Proofpoint reports no in-the-wild activity.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The source presents a consent phishing method in which the Entra consent step ran as designed and a deceived user accepted; no product control is described as failing.

## Sources

- [Original primary report — Proofpoint Threat Insight, BluePhishing: Initial Access via Third-Party Agent Blueprint Consent (Rachel Rabin, dated 2026-11-09; page metadata gives 2026-11-07, modified 2026-11-09)](https://www.proofpoint.com/us/blog/threat-insight/BluePhishing-Initial-Access-via-Third-Party-Agent-Blueprint-Consent)
- [Discovery catalog — AIDEFEND SecureFlow SF-0110 metadata, BluePhishing: Consenting to a Malicious Entra Agent Blueprint Lets an Attacker Create Agent Identities (cites the same Proofpoint report)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0110-bluephishing-entra-agent-blueprint-consent/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0160 (2026-11-24)](https://aidefendlabs.com/en/aia/aidefend-aia0160/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
