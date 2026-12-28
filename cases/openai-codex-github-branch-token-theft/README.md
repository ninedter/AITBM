# OpenAI Codex Command Injection: Malicious GitHub Branch Names as a Token-Theft Path

**Date:** 2026-05-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** BeyondTrust tested the pre-fix Codex cloud task setup path that accepted a GitHub branch parameter and retrieved a repository with a delegated OAuth token. The controlled report does not establish an AITBM assessment of a production tenant, so this record has no ERS.

**Outside boundary:** The separate local auth.json path presupposes endpoint credential access and is not a consequence of branch-name control alone. The report does not measure the token’s effective repository scope, a GitHub App installation token, or post-fix regression behavior.

## Observation

BeyondTrust reproduced branch-parameter command injection in pre-fix Codex cloud task setup and recovered a GitHub OAuth user token in the web task output. In a separate controlled variant, a crafted GitHub repository branch triggered token delivery to a researcher-owned server. The local auth.json route required prior endpoint credential access. The report dates staged fixes from December 2025 through January 2026; it does not report victim exploitation.

## Scoring disposition

Cn-1 remains unscored. BeyondTrust directly observed a Cn-1 failure in the task setup path and the exposure of a GitHub OAuth user token, but a controlled research test does not count as evidence for a Cn-1 score. No victim incident or exact SecureFlow/ATLAS case for this branch-token path is established.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.2–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. Task setup passed the branch name into a shell command, so commands hidden in the name were executed. [Source](https://www.beyondtrust.com/blog/entry/openai-codex-command-injection-vulnerability-github-token): Command Injection Vulnerability Technical Deep Dive
- **Reach:** Account or added item. The attacker must create or rename a branch in the GitHub repository that victims use with Codex, which the report says needs the right access to that repository. [Source](https://www.beyondtrust.com/blog/entry/openai-codex-command-injection-vulnerability-github-token): Automated Token Exfiltration Through GitHub Branch Command Injection
- **Impact:** Full control. The researchers' injected commands ran in the task environment and delivered a GitHub user token to their own server. [Source](https://www.beyondtrust.com/blog/entry/openai-codex-command-injection-vulnerability-github-token): Automated Token Exfiltration Through GitHub Branch Command Injection
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief — OpenAI Codex Command Injection: Malicious GitHub Branch Names as a Token-Theft Path (published 2026-05-03)](https://aidefendlabs.com/en/aia/2026-05/002-openai-codex-github-branch-token-theft.html)
- [Primary source — Tyler Jespersen, BeyondTrust Phantom Labs: How Command Injection Vulnerability in OpenAI Codex Leads to GitHub Token Compromise (2026-03-30)](https://www.beyondtrust.com/blog/entry/openai-codex-command-injection-vulnerability-github-token)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
