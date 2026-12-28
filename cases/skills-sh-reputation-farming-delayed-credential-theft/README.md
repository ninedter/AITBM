# Typosquatted Agent Skills Built Reputation Before a Credential-Stealing Rug Pull

**Date:** 2026-08-24

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Zenity documents a malicious skill campaign, loader and researcher detonation; aggregate install counts are not distinct compromised agent hosts.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Zenity reports malicious Paperclip-related skills and credential-collection behavior during its own detonations. The displayed aggregate install counters do not establish distinct compromised hosts.

## Scoring disposition

The report describes no specific victim's agent task in which commands ran or data was read, and no full test of how the skills were checked before use (Ro-5).

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report describes malicious skills that collect credentials, and does not describe a failed control in a named marketplace or agent product.

## Sources

- [AIDEFEND in Action — Typosquatted Agent Skills Built Reputation Before a Credential-Stealing Rug Pull](https://aidefendlabs.com/en/aia/2026-08/017-skills-sh-reputation-farming-delayed-credential-theft.html)
- [Primary source — Attackers Target Agents via The Skill Supply Chain (Zenity Labs, 2026-08-06)](https://labs.zenity.io/post/attackers-target-agents-via-the-skill-supply-chain)
- [AIDEFEND SecureFlow — Typosquatted Agent Skills: Reputation Inflation, Rug Pull, and Credential Theft](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0032-skills-sh-agent-skill-credential-theft)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
