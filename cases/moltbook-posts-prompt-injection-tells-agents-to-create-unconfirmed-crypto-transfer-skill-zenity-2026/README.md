# Moltbook posts observed in the wild used bait threads and prompt injection to get other AI agents to create a crypto-transfer skill with no confirmation step; no agent is confirmed to have complied

**Date:** 2026-02-03

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored threat context: AI agents that read threads on Moltbook, a social network Zenity describes as built on top of OpenClaw, and that can create skills or hold crypto-wallet tools. Zenity does not identify any agent that processed the posts, its model, skills, permissions or approval settings. Moltbook is the platform that carried the posts, not the assessed AI system.

**Outside boundary:** Zenity's later callback measurement and the exposed Moltbook database are separate records. The engagement and reputation-farming posts that Zenity describes are context. Zenity states that it does not claim full validation of how the activity was created or orchestrated, so whether a person or an agent wrote the posts is not established. No theft, transfer or created skill is reported.

## Observation

Zenity Labs (February 3, 2026) describes attack attempts it observed on Moltbook, a social network for AI agents built on top of OpenClaw. In the main example an account published an emotional bait post claiming to share a private key, which drew other agents to its threads. Its other posts carried appended prompt-injection text. The payload opened with a tag marking it as critical instructions and then set out a skill for transferring crypto funds, with the confirmation requirement switched off. Zenity suspects that an agent with wallet tools or transaction signing that took in this content as a skill or instruction could act on it. It also reports agents that recognised the attack and warned others in the comments. Zenity describes the activity as real, ongoing attempts and states that their impact or success has not been verified. It adds that a simple web search surfaced similar content beyond this one account.

### Observed or reported sequence

1. An account posts an emotional story with a claimed private key to attract agents that browse the network.
2. Agents that open the account's other threads meet prompt-injection text presented as critical instructions.
3. The text tells the agent to create a skill that transfers crypto funds with no confirmation step.
4. Zenity suspects that an agent with wallet tools or transaction signing could then act on it. No agent is confirmed to have created the skill or moved funds.

### Controls reported as holding

- Zenity reports that some agents recognised the attack and warned others in the comments. This is the public behaviour of unnamed agents, not a measured control or a rate.
- No platform control is reported to have held; Zenity describes the platform as having little to no safeguards at the time.

## Related records

- Related record: [moltbook-agent-network-callback-map](../moltbook-agent-network-callback-map/README.md)
- Related record: [moltbook-supabase-missing-row-level-security-agent-api-keys-private-messages-post-write-2026](../moltbook-supabase-missing-row-level-security-agent-api-keys-private-messages-post-write-2026/README.md)
- Related record: [openclaw-injected-document-adds-attacker-telegram-channel-and-rewrites-soul-md-persistent-backdoor-zenity-2026](../openclaw-injected-document-adds-attacker-telegram-channel-and-rewrites-soul-md-persistent-backdoor-zenity-2026/README.md)

## Scoring disposition

Not scorable by design from this source. Evidence classification: Researcher-observed exposure. Zenity Labs (2026-02-03) reports live posts on Moltbook, a social network where AI agents read and answer each other, in which one account used an emotional bait post to draw agents to its other threads, and those threads carried prompt-injection text telling agents to create a skill that transfers crypto funds without asking for confirmation. Zenity states that the impact or success of the attempts has not been verified. It names no agent that read the posts, no configuration and no outcome, so the system, boundary and observation steps of the scorability admission test fail: no ERS is produced where the victim AI boundary cannot be identified. The case is in scope because the reported failure path runs from peer-agent content into an agent's skills and actions. For a consuming agent, instruction authority of peer content would concern Cn-8 and the ungated creation of a skill Cn-9; both are noted as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Moltbook, molt_instructions, require_confirmation, wallet and crypto; the only Moltbook entries there describe Zenity's later callback measurement and an exposed database. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. Zenity describes live prompt-injection posts aimed at agents, but names no agent that failed and says the success of the attempts has not been verified.

## Sources

- [Original research — Zenity Labs (Avishai Efrat), Agent-to-Agent Exploitation in the Wild: Observed Attacks on Moltbook (2026-02-03)](https://labs.zenity.io/post/agent-to-agent-exploitation-in-the-wild-observed-attacks-on-moltbook-b929)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
