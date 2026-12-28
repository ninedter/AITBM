# Phished device-code approval lets an attacker steer GitHub Copilot CLI sessions and plant Copilot Memory (lab simulation)

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: a Microsoft lab in which a victim test GitHub account approved, on GitHub's genuine verification page, a device-code sign-in started by a researcher-controlled client using the public GitHub Copilot CLI client identifier and requesting the repo, read:user, read:org, gist and codespace scopes; the account had an active Copilot CLI session with remote control enabled and permitted by policy, Copilot Memory enabled, cloud session storage enabled and access to private repositories. The Copilot CLI version is not stated.

**Outside boundary:** Microsoft states the four outcomes were not observed in the wild or in the Storm-2372 and EvilTokens device-code campaigns it cites. The phishing technique applies to any public device-flow client; repository access reflects requested scopes and account permissions rather than a property of Copilot CLI. Sessions with remote control disabled, offline machines and Microsoft Defender's detections and disruption action (product guidance; Microsoft says it validated the disruption action in its research environment) are not assessed.

## Observation

Microsoft Security Research examined what an attacker can do with a phished OAuth device-code authorization when the target is an AI coding agent, using GitHub Copilot CLI as the example. In a controlled lab, the attacker-controlled client started a device-code request with the public Copilot CLI client identifier and chosen scopes, and the victim test account approved it on the real GitHub verification page; the client then signed in without further interaction. With that authorization the researchers steered an active, remotely controllable Copilot CLI session so that the agent ran a command on the test machine (subject to the session's approval prompts and local permissions), added misleading entries through the /memory command, read cloud-synced sessions including ones from before the test, and accessed private repositories available to the account. Microsoft describes these as features working as designed, reports no in-the-wild observation, and presents two Defender XDR detections and a disruption action for GitHub Enterprise Managed Users developed during the research.

### Observed or reported sequence

1. The attacker-controlled client starts a GitHub device-code request using the public Copilot CLI client identifier and requests scopes including repo.
2. The attacker sends the code and the genuine GitHub verification link to the user under a pretext such as a licence check.
3. The user approves the request on github.com, and the attacker's client receives the delegated OAuth token.
4. Depending on enabled features and policy, the token is used to steer an active remote-controllable Copilot CLI session, add Copilot Memory entries, read cloud-synced sessions and access private repositories.

### Controls reported as holding

- Microsoft reports that the remotely steered command ran subject to the session's approval prompts and local operating-system permissions, and that remote steering does not apply when remote control is disabled, the session is not running or the machine is offline; the lab settings for these prompts are not published, so no control outcome is scored.

## Scoring disposition

Cn-5, Cn-9 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. AIDEFEND SecureFlow flow aidefend-research-sf0094 identifies this exact GitHub Copilot CLI device-code case and cites the same Microsoft report as its primary source, so a registry-admitted secureflow/atlas class link exists. No complete current anchor is established: Microsoft describes all four outcomes as existing features working as designed after a test user approved an attacker-initiated device-code request, so the observed failure is a human authorization decision rather than a measured identity-binding, memory-write or scope control. The remote command ran subject to the session's approval prompts and local permissions, whose settings are not published; the token's binding properties, the remote-control and memory policies, and the Copilot CLI version are not stated; and each outcome depends on account permissions and enabled features.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. Microsoft describes a phishing method that abuses features working as designed. It reports no bypassed control of Copilot CLI.

## Sources

- [Original primary report — Microsoft Security blog, The risks of device code authentication for AI coding agents (Uri Oren, Dor Edry and Microsoft Security Research, 2026-11-17)](https://www.microsoft.com/en-us/security/blog/2026/11/17/the-risks-of-device-code-authentication-for-ai-coding-agents/)
- [Discovery catalog / admitting route — AIDEFEND SecureFlow SF-0094 metadata, GitHub Copilot CLI: Phished Device Code Authorization Enables Session Steering and Memory Poisoning (cites the same Microsoft report; the class link does not supply a complete anchor here)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0094-copilot-cli-device-code-session-steering/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0144 (2026-11-17)](https://aidefendlabs.com/en/aia/aidefend-aia0144/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
