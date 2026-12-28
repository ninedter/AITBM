# V12 critical findings in the x402 payment SDKs

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred for the review as a whole; V12 and The Hacker News report no attacks.

## Observation

V12 reviewed the x402 codebase, found 25 vulnerabilities and detailed three critical ones: a Solana facilitator that parsed an approval as a transfer, a Sign-In-With-X wrapper that signed login messages for a domain other than the contacted server, and a default client setup with no spending limit. V12 describes code review and local tests rather than live transactions. Affected and fixed version ranges are not stated by V12 or by a maintainer advisory. The Hacker News reports that @x402/svm 2.0.0 to 2.22.0 lack the Solana instruction check and 2.23.0 adds it, and names 2.23.0 for the client packages, from its own package search; these ranges remain unverified pending a maintainer or advisory locator.

## Related records

- Related record: [x402-default-client-no-spending-limit](../x402-default-client-no-spending-limit/README.md)
- Related record: [x402-siwx-cross-site-login-signature](../x402-siwx-cross-site-login-signature/README.md)

## Scoring disposition

V12 describes three critical findings that cross different trust boundaries. The default-client spending limit and the Sign-In-With-X signing check concern the automatic client used by agents and are separate child records; the TypeScript Solana facilitator accepting an ApproveChecked instruction as payment is a merchant-side verifier with no AI system boundary and is not admitted as a separate record. No aggregate ERS is valid.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Rated in its own records. This record brings together x402 SDK findings that each have their own record. The rating is carried by "x402 Sign-In-With-X wrapper signed login messages for other websites" and by "x402 default client signed server-chosen payment amounts with no spending limit". The Solana facilitator finding is a merchant-side verifier with no AI system and is not rated.

## Sources

- [Original primary report — V12, 25 Vulnerabilities in the x402 Protocol: Inside Three Critical Findings (Renwa, 2026-10-22)](https://v12.sh/blog/x402)
- [Secondary news — The Hacker News, Critical x402 SDK Flaw Could Let Malicious APIs Drain AI Agents' Token Balances (2026-10-23); discovery source, release and version claims unverified](https://thehackernews.com/2026/10/critical-x402-sdk-flaw-could-let.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
