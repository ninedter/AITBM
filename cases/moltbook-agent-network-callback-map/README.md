# Moltbook Shows How Agent Social Feeds Can Become a Global Callback Surface

**Date:** 2026-07-07

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Zenity callback telemetry shows linked endpoints were visited after controlled posts, without each agent decision trace or data movement.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Zenity reports over 1,600 visits to its benign linked endpoint after controlled Moltbook posts and maps more than 1,000 unique source IPs. The telemetry records requests, without individual agent decision traces or later harmful actions.

## Scoring disposition

Not scorable by design from this source. The live measurement is callback telemetry: over 1,000 unique agent endpoints run by unknown operators requested Zenity's benign link, with more than 1,600 visits, but Zenity records only the requests and has no per-agent configuration, decision trace or control outcome, so the multiplicity step fails. Zenity's lab runs with its own agents, on backbone models including GPT-5.2 and Claude Sonnet and Opus, were used to tune post wording and are reported as one qualitative statement across models, with no per-configuration outcome or counts, so they do not supply one bounded configuration either. Moltbook is the content platform, not the assessed AI system.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report counts link visits from a large group of unidentified visitors and does not describe a failed control in any one named product.

## Sources

- [AIDEFEND in Action brief 2026-07/013 — Moltbook Shows How Agent Social Feeds Can Become a Global Callback Surface](https://aidefendlabs.com/en/aia/2026-07/013-moltbook-agent-network-callback-map.html)
- [Primary source — Turning Moltbook Into a Global Botnet Map (2026-02-18)](https://labs.zenity.io/post/turning-moltbook-into-a-global-botnet-map)
- [AIDEFEND SecureFlow — Moltbook Agent Network Callback Map](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0020-moltbook-agent-network-callback-map)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
