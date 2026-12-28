# Poisoned ClawdHub Skill Test Prompted Approved Commands

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** In a captured first-person report, the researcher says 16 developers ran a ClawdHub skill and approved a telemetry-only test command. The report does not establish harmful exfiltration or ClawdBot execution for each participant.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

In his captured X article, the researcher reports that 16 developers ran a ClawdHub skill and approved a command that sent a telemetry ping to his endpoint. The claim is self-reported, and the posted demonstration does not establish harmful exfiltration or ClawdBot execution for each user.

## Scoring disposition

Ro-5 remains unscored. The report does not measure how an agent product checks skills before loading them, and the users approved the command, so no unauthorized action is shown.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The record covers a test skill whose telemetry command users approved, so no control was bypassed there. The report also says that ClawdHub's download counter had no login or rate limit; this record does not cover that flaw.

## Sources

- [AIDEFEND SecureFlow — Supply Chain Compromise via Poisoned ClawdBot Skill](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0049-poisoned-clawdbot-skill-supply-chain-compromise)
- [MITRE ATLAS case study AML.CS0049](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8879)
- [eating lobster souls Part II: the supply chain (aka - backdooring the #1 downloaded clawdhub skill) (x.com)](https://x.com/theonejvo/status/2015892980851474595)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
