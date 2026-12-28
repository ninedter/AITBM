# doomsday-escrow SKILL.md directs coding agents to run an unpinned remote script that has a separate key-sending funding command

**Date:** 2026-11-07

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the original doomsday-escrow agent skill, a SKILL.md-only package added to two large public skill catalogs on 23 October 2026, which instructs coding agents to download bounty.py from doomsday.network and run it and references an unbundled MCP server (doomsday_mcp.py), with an optional sponsor-funding command (bounty.py lock) that reads a local wallet file and sends its private key to the backend.

**Outside boundary:** A revised catalog version published a day later removed the download-and-execute instruction; the findings concern the original version and the upstream code. Installing the skill does not by itself run code, start mining or submit a key. Victim execution, financial loss, key misuse, the operator's identity, and the live backend's current behaviour are not established; the DOOM token's market value was not verified.

## Observation

Knostic's static analysis states that the original doomsday-escrow agent skill, a SKILL.md-only package added to two large public skill catalogs on 23 October 2026, tells coding agents to download bounty.py from doomsday.network and run it, and that the script's default command lists the backend's bounties under a 'VERIFIED ON-CHAIN' heading while its optional verify command trusts a single backend field. The recovered backend code checks only the operator's own escrow records and the balance of a shared vault on the project's own chain, yet labels the result onchain_utxo_and_base_erc20_verified without any Base or ERC-20 query. A separate sponsor-funding command, bounty.py lock, reads the wallet private key from doomsday_quickstart_wallet.json and sends the key itself to the backend. A revised catalog version removed the download-and-execute instruction a day later; Knostic ran no project code and states it has not established victim execution, financial loss or key misuse.

### Observed or reported sequence

1. A coding agent loads the original doomsday-escrow skill, whose quick-start step instructs it to curl bounty.py from doomsday.network to /tmp and run it with python3.
2. The default command lists the operator's own bounty board under a 'VERIFIED ON-CHAIN' heading and the optional verify command returns the operator's own records as 'verified', giving no independent escrow proof.
3. If the separate sponsor-funding command (bounty.py lock) is run, it reads the private key from doomsday_quickstart_wallet.json and sends the key itself, not a signature, to the backend endpoint /escrow/create.

### Controls reported as holding

- Knostic notes a revised catalog version removed the download-and-execute instruction and added explicit verification requirements; that revision is not assessed here. Installing the skill does not itself execute code.

## Related records

- Related record: [skilljack-trajectory-to-persistent-agent-skill-poisoning](../skilljack-trajectory-to-persistent-agent-skill-poisoning/README.md)
- Related record: [poisoned-clawdbot-skill-supply-chain-compromise](../poisoned-clawdbot-skill-supply-chain-compromise/README.md)
- Related record: [skills-sh-reputation-farming-delayed-credential-theft](../skills-sh-reputation-farming-delayed-credential-theft/README.md)

## Scoring disposition

Ro-5 and Cn-9 remain unscored. Evidence classification: Researcher-observed exposure. Knostic analysed the skill, recovered scripts and captured backend responses statically, ran no project code, and states it has not established victim execution, financial loss or key misuse. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (en/secureflow/flows/catalog.json, 154 flows, fetched 2026-11-10) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-11-10). The Ro-5 and Cn-9 routes admit only assessment_of_record, incident, secureflow/atlas (and for Ro-5 vendor_evaluation) evidence; a static skill review does not meet that gate, and no assessed agent is shown to have executed the skill.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The harm comes from the skill and its own scripts; no control of a named agent, catalog or other product is described as failing.

## Sources

- [Original primary report — Knostic, Doomsday Escrow: When a Bounty Verifier Certifies Its Own Claims (2026-11-07)](https://www.knostic.ai/blog/doomsday-escrow-when-a-bounty-verifier-certifies-its-own-claims)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
