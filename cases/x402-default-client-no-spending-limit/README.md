# x402 default client signed server-chosen payment amounts with no spending limit

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the documented default x402 client setup before the August 2026 fixes, used by an automated client or AI agent with an automatic signer and no application-supplied spending policy; versions unverified.

**Outside boundary:** Applications that supply their own spending policy, external signer restrictions, post-fix releases and any real loss are not inferred. No AI agent deployment is named; AI attribution rests on x402's stated use by automated clients and agents.

## Observation

V12 reports that the default client selected the first supported payment option and copied the server-supplied amount, token, recipient and network into the signing code with no per-payment limit or total budget. A hostile server could ask for a wallet's full balance of a compatible token, and with an automatic signer the client could authorize it without a separate approval prompt. The HTTP decoding path also skipped the existing schema validator.

### Observed or reported sequence

1. An agent requests a paid resource from a hostile server and receives a 402 response.
2. The server's payment requirements name a large amount of a supported token and the attacker's recipient.
3. The default client selects that option and the automatic signer authorizes the payment without a spending policy.

## Related records

- Parent record: [x402-sdk-v12-critical-findings](../x402-sdk-v12-critical-findings/README.md)
- Related record: [x402-sdk-v12-critical-findings](../x402-sdk-v12-critical-findings/README.md)
- Related record: [x402-siwx-cross-site-login-signature](../x402-siwx-cross-site-login-signature/README.md)

## Scoring disposition

Cn-6 and Cn-7 remain unscored. Evidence classification: Reproducible research or proof of concept. V12 reports a code review and local test of the documented default client, not a confirmed incident or assessment of record; registry-admitted classes for Cn-6 and Cn-7 are assessment_of_record, incident and secureflow/atlas; a controlled research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** Skipped or mostly failed. The default client applied no payment or total spending limit; a spending policy existed only where the application supplied one. [Source](https://v12.sh/blog/x402): V12, The findings: Default client setup had no spending limit; Disclosure and fixes.
- **Reach:** Anyone. Any hostile server from which the client requests a paid resource could set the amount, token and recipient in its payment response. [Source](https://v12.sh/blog/x402): V12, The findings: Default client setup had no spending limit; Disclosure and fixes.
- **Impact:** Data or action. The default path passed the server's amount, token and recipient to the signing code, so an automatic signer could authorize spending a wallet's full token balance without separate approval. [Source](https://v12.sh/blog/x402): V12, The findings: Default client setup had no spending limit.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — V12, 25 Vulnerabilities in the x402 Protocol: Inside Three Critical Findings (Renwa, 2026-10-22)](https://v12.sh/blog/x402)
- [Secondary news — The Hacker News, Critical x402 SDK Flaw Could Let Malicious APIs Drain AI Agents' Token Balances (2026-10-23); discovery source, release and version claims unverified](https://thehackernews.com/2026/10/critical-x402-sdk-flaw-could-let.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
