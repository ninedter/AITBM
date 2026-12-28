# OpenClaw 'ClawJacked': Website-to-Local Agent Takeover via Loopback Trust and WebSocket Abuse

**Date:** 2026-04-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Oasis’s original OpenClaw whitepaper describes browser-to-loopback WebSocket weaknesses, trusted-localhost pairing and unthrottled or unlogged local password attempts. Gateway control remains conditional on successful authentication; the companion post reports a completed takeover in the researchers' own test, and neither a real victim nor every possible downstream command is established.

**Outside boundary:** Unobserved downstream execution, victim configurations and current assessment assurance are not inferred. The cited report is controlled research/advisory without an assessment of record, confirmed victim incident, or verified exact SecureFlow/ATLAS case. Current candidate anchors admit only those latter classes; research_configuration is a boundary kind, not an admitted scoring class. No verified registry-admissible evidence class; research configuration alone cannot place the anchor.

## Observation

Oasis reported three OpenClaw local-gateway weaknesses involving origin validation, automatic localhost pairing and unthrottled or unlogged loopback password guesses. In affected browser and gateway configurations, a malicious webpage could reach the loopback WebSocket and attempt to cross the gateway boundary. Full chat, configuration or node-control access required successful authentication with a password or token; the whitepaper does not show a password being guessed, and the companion post reports that the researchers' own test page guessed the gateway password and used the agent with full permissions. No real victim is reported. The reported issues were fixed in version 2026.2.25 and later.

## Scoring disposition

Oasis’s original OpenClaw whitepaper describes browser-to-loopback WebSocket weaknesses, trusted-localhost pairing and unthrottled or unlogged local password attempts. Gateway control remains conditional on successful authentication; the companion post reports a completed takeover in the researchers' own test, and neither a real victim nor every possible downstream command is established. No assessment of record, confirmed incident class or exact SecureFlow/ATLAS case was found for this configuration. The record remains unscored under the existing admission rules. Origin and authentication behavior are not data/model poisoning tests. The evidence covers the tested gateway state only and does not show missing controls across the product.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. The gateway had password, pairing and rate-limit controls, but loopback connections were exempt: pairing was automatic and password attempts were not throttled or logged. [Source](https://pages.oasis.security/rs/106-PZV-596/images/openclaw-vulnerability.pdf?version=0): Oasis PDF pages 5-10
- **Reach:** Anyone. A malicious web page opened in the victim's browser could reach the gateway's loopback WebSocket. [Source](https://pages.oasis.security/rs/106-PZV-596/images/openclaw-vulnerability.pdf?version=0): Oasis PDF pages 5-10
- **Impact:** Full control. In the researchers' test, a web page guessed the gateway password, connected with full permissions and used the agent. [Source](https://www.oasis.security/blog/openclaw-vulnerability): Proof of concept
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — OpenClaw 'ClawJacked': Website-to-Local Agent Takeover via Loopback Trust and WebSocket Abuse (originating whitepaper by Oasis)](https://aidefendlabs.com/en/aia/2026-04/005-openclaw-browser-to-local-agent-takeover.html)
- [Primary source — Technical Analysis of Cross-Origin WebSocket Exploitation in OpenClaw (2026-02-26)](https://www.oasis.security/resources/cross-origin-websocket-exploitation-openclaw)
- [Oasis Security — original ClawJacked technical whitepaper (2026-02-26)](https://pages.oasis.security/rs/106-PZV-596/images/openclaw-vulnerability.pdf?version=0)
- [Oasis Security: ClawJacked research post with the completed test (2026-02-26)](https://www.oasis.security/blog/openclaw-vulnerability)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
