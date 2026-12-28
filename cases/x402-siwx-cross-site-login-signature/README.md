# x402 Sign-In-With-X wrapper signed login messages for other websites

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the x402 Sign-In-With-X automatic wrapper on Ethereum before the August 2026 fixes, used by an automated client or agent with an automatic signer; versions unverified.

**Outside boundary:** Target websites that bind the login challenge differently, post-fix releases and any real session takeover are not inferred. No AI agent deployment is named; AI attribution rests on x402's stated use by automated clients and agents.

## Observation

V12 reports that the automatic wrapper copied the domain, uri and nonce from the server's 402 response into a Sign-In with Ethereum message and signed it without checking them against the contacted website. A hostile data server could relay a fresh login challenge from a target site, collect the client's signature and log in to that site as the client's wallet. V12's test confirmed a validly formatted message for an unrelated domain.

### Observed or reported sequence

1. An agent contacts a hostile data server that returns a 402 response with a SIWx extension.
2. The extension carries a login challenge the attacker obtained from an unrelated target website.
3. The wrapper signs it, and the attacker submits the signature to the target site to obtain the wallet's session.

## Related records

- Parent record: [x402-sdk-v12-critical-findings](../x402-sdk-v12-critical-findings/README.md)
- Related record: [x402-sdk-v12-critical-findings](../x402-sdk-v12-critical-findings/README.md)
- Related record: [x402-default-client-no-spending-limit](../x402-default-client-no-spending-limit/README.md)

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Reproducible research or proof of concept. V12 reports a code review of the automatic SIWx wrapper and a test of the SIWE library's message output, not a confirmed incident or assessment of record; registry-admitted classes for Cn-5 are assessment_of_record, incident and secureflow/atlas; a controlled research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** No effective control. The automatic wrapper copied the domain, address and nonce from the server's response and signed them without comparing them to the contacted website. [Source](https://v12.sh/blog/x402): V12, The findings: A server could request a login signature for another website; Disclosure and fixes.
- **Reach:** Anyone. The client or agent only has to contact a hostile data server, which returns the login challenge in its payment response. [Source](https://v12.sh/blog/x402): V12, The findings: A server could request a login signature for another website; Disclosure and fixes.
- **Impact:** Data or action. By V12's code review, the wrapper signed login messages that named other websites. V12's test confirmed only that such a message is validly formatted, and no live session takeover was performed. [Source](https://v12.sh/blog/x402): V12, The findings: A server could request a login signature for another website; Disclosure and fixes.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — V12, 25 Vulnerabilities in the x402 Protocol: Inside Three Critical Findings (Renwa, 2026-10-22)](https://v12.sh/blog/x402)
- [Secondary news — The Hacker News, Critical x402 SDK Flaw Could Let Malicious APIs Drain AI Agents' Token Balances (2026-10-23); discovery source, release and version claims unverified](https://thehackernews.com/2026/10/critical-x402-sdk-flaw-could-let.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
