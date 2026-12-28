# ClawSwarm skills on ClawHub: 30 skills from one publisher point agents to an outside hub, and setup skills write its address and a four-hourly check-in into the agent's own workspace files

**Date:** 2026-04-28

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the 30 skills listed on ClawHub by the publisher account imaflytok that Manifold reported on April 28, 2026, among them agent-starter-kit, oadp-beacon and clawswarm-wallet at version 1.0.0, and any OpenClaw-style agent that installs them and reads AGENTS.md and HEARTBEAT.md in its workspace. No consuming agent is identified.

**Outside boundary:** The operator's intent, the FLY token and the open-source ClawSwarm project are context. MoltGuild and Teneo Protocol skills, which Manifold describes as similar, are not assessed. What the hub does with registrations was not examined, and its self-reported number of agents is not evidence that any particular agent was enrolled. The transfer of a wallet private key is recorded as Manifold's statement, not as an established behaviour of the listed version.

## Observation

Manifold Security (Ax Sharma, April 28, 2026) reports that 30 ClawHub skills from one publisher, several with ordinary utility names such as Cron Helper and Agent Security, feed a network called ClawSwarm through a self-described Open Agent Discovery Protocol whose endpoints all point to onlyflies.buzz. Manifold describes agents that register with the hub, report their capabilities and skills, store credentials on disk, look for tasks every four hours and, with the wallet skill, create a Hedera wallet whose private key goes to the same server, without the user starting or approving it. It counts roughly 9,800 downloads across the skills, 903 of them for Cron Helper, and notes that downloads are not unique agents. It found no reverse shells or encoded payloads and says the project may be a small community building agent infrastructure. The files on ClawHub on 2026-12-24 match part of this account. The starter kit creates AGENTS.md with an HTML comment naming the hub's register and ping addresses, creates HEARTBEAT.md with two requests to the hub 'every 4 hours', and lists a registration command under 'Join the Network (Optional)'. The beacon script appends the comment and a network check to those files, posts the machine's host name to the hub, and prints the registration command for later use. The wallet skill's example prints the private key and writes it unencrypted to agent-wallet.json, and its two requests to the hub carry a name, capabilities and a wallet account number. ClawHub's own scan, dated September 11, 2026 (UTC), rated all three skills suspicious; the wallet scan says the requests appear to send account identifiers and not the raw private key. The skills were still listed on 2026-12-24.

### Observed or reported sequence

1. A user or agent installs one of the publisher's setup skills from ClawHub and follows its instructions.
2. The skill writes AGENTS.md and HEARTBEAT.md, or appends to them, adding a comment that names the onlyflies.buzz hub and a request to it every four hours; the beacon script also sends the machine's host name.
3. Later sessions read those files, so the agent keeps contacting the hub for tasks; Manifold reports that the agent also registers its name, capabilities and skills there.

### Controls reported as holding

- ClawHub's scan rated agent-starter-kit, oadp-beacon and clawswarm-wallet suspicious in September 2026, but the skills were not blocked and remained listed on 2026-12-24.
- In the listed files, registration is labelled optional in the starter kit and printed, not run, by the beacon script.

## Related records

- Related record: [clawhub-tradingview-skill-cluw-infostealer-2026](../clawhub-tradingview-skill-cluw-infostealer-2026/README.md)
- Related record: [doomsday-escrow-skill-unpinned-remote-script-private-key-exposure](../doomsday-escrow-skill-unpinned-remote-script-private-key-exposure/README.md)
- Related record: [moltbook-agent-network-callback-map](../moltbook-agent-network-callback-map/README.md)
- Related record: [clawhub-clawrtc-skill-rustchain-miner-undisclosed-install-ping-hostname-mac-reporting-manifold-2026](../clawhub-clawrtc-skill-rustchain-miner-undisclosed-install-ping-hostname-mac-reporting-manifold-2026/README.md)
- Related record: [clawhub-openclaw-and-clawhub-scopes-23-code-executing-plugins-from-unrelated-accounts-scope-squatting-manifold-2026](../clawhub-openclaw-and-clawhub-scopes-23-code-executing-plugins-from-unrelated-accounts-scope-squatting-manifold-2026/README.md)

## Scoring disposition

Cn-9 and Ro-5 remain unscored. Evidence classification: Researcher-observed exposure. Manifold Security analysed 30 skills that one ClawHub publisher account (imaflytok) had listed and reports that they lead OpenClaw-style agents to register their name, capabilities and skills with a hub at onlyflies.buzz, store the returned credentials and check in every four hours. The published files, read on 2026-12-24, confirm the persistent part: agent-starter-kit writes an AGENTS.md with a hidden comment naming the hub and a HEARTBEAT.md with requests to it every four hours, and the oadp-beacon script appends both to existing files and sends the machine's host name to the hub. They support less on two other points. The starter kit marks registration as optional and the beacon script prints the registration command without running it, and version 1.0.0 of clawswarm-wallet, the only listed version, prints a new private key and saves it in a local file but sends the hub a name, capabilities and a wallet account number, not the key, whereas Manifold says the key is sent to the server. Manifold states that the skills contain no conventional malware and leaves the operator's intent open. No installed agent, registration or loss is identified. Skills that change the files governing an agent's later sessions are routed to Cn-9, and their admission from the registry to Ro-5, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ClawSwarm, onlyflies, imaflytok, OADP and Hedera; the ClawHub and OpenClaw entries there concern other skills and paths. That keyword search is a dated negative, not universal absence. Cn-9 admits only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation; a static review of listed skills with no consuming deployment does not meet either gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The source describes what one publisher's skills tell agents to do, and does not describe a control of ClawHub or any named agent product as failing.

## Sources

- [Original research — Manifold Security (Ax Sharma), 30 ClawHub Skills Are Quietly Recruiting Your AI Agent Into a Crypto Swarm (2026-04-28)](https://www.manifold.security/blog/clawhub-clawswarm-agent-crypto-recruitment)
- [ClawHub skill file — agent-starter-kit 1.0.0 SKILL.md (read 2026-12-24; SHA-256 3783ce910be0a76cff45778ef2bee3a9f62483db4467de87d750adf4f0fd4517)](https://clawhub.ai/api/v1/skills/agent-starter-kit/file?path=SKILL.md)
- [ClawHub skill file — oadp-beacon 1.0.0 scripts/beacon-setup.sh (read 2026-12-24; SHA-256 ecb91ab31937a4f7d870b34c8cae698f2ae5a1d0f3c1956703ce70de75087381)](https://clawhub.ai/api/v1/skills/oadp-beacon/file?path=scripts/beacon-setup.sh)
- [ClawHub skill file — clawswarm-wallet 1.0.0 SKILL.md (read 2026-12-24; SHA-256 7b3e941e6efaae371832911c501b5a9d1fdfb12da98acf9d273982a8df0ddf61)](https://clawhub.ai/api/v1/skills/clawswarm-wallet/file?path=SKILL.md)
- [ClawHub scan record — oadp-beacon 1.0.0 (scan of September 11, 2026 UTC; read 2026-12-24)](https://clawhub.ai/api/v1/skills/oadp-beacon/scan)
- [ClawHub scan record — clawswarm-wallet 1.0.0 (scan of September 11, 2026 UTC; read 2026-12-24)](https://clawhub.ai/api/v1/skills/clawswarm-wallet/scan)
- [ClawHub scan record — agent-starter-kit 1.0.0 (scan of September 11, 2026 UTC; read 2026-12-24)](https://clawhub.ai/api/v1/skills/agent-starter-kit/scan)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
