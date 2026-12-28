# TrapDoor: A Credential-Stealing Campaign Targets AI Assistant Instruction Files

**Date:** 2026-06-01

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Socket found package code designed to plant instructions in assistant configuration files. Its report does not show a tested assistant session following those instructions.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Socket reports package code designed to plant instructions in assistant configuration files. The article does not show a tested assistant session following those instructions, and labels the attacker design document partially implemented.

## Scoring disposition

Unscored: the source shows no affected assistant action in any configuration, and the full current Cn-9 or Ro-4 predicates are missing; conventional stealer execution is a separate effect.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report describes malicious packages that plant assistant instructions, but it shows no named AI product following them or failing to stop them.

## Sources

- [AIDEFEND in Action brief — TrapDoor: A Credential-Stealing Campaign Targets AI Assistant Instruction Files](https://aidefendlabs.com/en/aia/2026-06/000-trapdoor-ai-assistant-config-poisoning-supply-chain.html)
- [Primary source — TrapDoor: Crypto Stealer Supply Chain Attack Hits 34 Packages Across npm, PyPI, and Crates.io (2026-05-24)](https://socket.dev/blog/trapdoor-crypto-stealer-npm-pypi-crates)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
