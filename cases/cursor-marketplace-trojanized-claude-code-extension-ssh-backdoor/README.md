# Cursor's extension marketplace served trojanized Claude Code extension builds that planted an SSH backdoor

**Date:** 2026-10-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Cursor IDE on macOS and Windows installing or auto-updating the extension Anthropic.claude-code at versions 2.1.312 or 2.1.313 from the Cursor VS Code Extension Marketplace between about 2:27am and 1:35pm PT on October 29, 2026. The tampered extension.js prepends a loader to the legitimate bundle.

**Outside boundary:** Microsoft states the malicious packages were never published or distributed from the Microsoft Visual Studio Marketplace or npm @anthropic-ai/claude-code; Anthropic, as relayed by StepSecurity, states its official channels are not affected and that 2.1.313 was never published to Open VSX or the Visual Studio Marketplace; Cursor states it has no evidence that the official distribution is affected. StepSecurity downloaded the Open VSX 2.1.312 build and verified it clean. Linux exposure is not stated by Cursor. Cursor's November 13 update states that the attacker used a stolen credential from exposed data from its internal system to place the tampered copies in the cache serving the marketplace and that at most 5,000 users who requested specific cached versions that day potentially received them; no count of confirmed compromised hosts is published, and StepSecurity and Socket report the same up-to-5,000 figure, which is potential exposure only. The upstream compromise Cursor describes, an access key Cursor had issued to Fireworks used to copy coding-agent traces and reach select SaaS tools, is outside this marketplace boundary. Fireworks reports two separate October 2026 incidents, recorded in fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach and fireworks-ai-october-2026-development-environment-production-access; Cursor's update does not say which of them exposed the key, so this record links to both.

## Observation

Cursor reports that tampered builds of Anthropic's Claude Code extension, versions 2.1.312 and 2.1.313, were available in its extension marketplace for macOS and Windows for about eleven hours on October 29, 2026, and that Anthropic did not develop them. The injected loader collects host details and environment-variable names, appends an attacker SSH key to authorized_keys, tries to enable SSH, opens a reverse tunnel and installs persistence. Cursor removed the builds, shut down and rebuilt the marketplace after rotating keys, found no other tampered extensions, and had the attacker server taken offline. Cursor states that enabling the local SSH service needs administrator rights, so on most macOS and Windows hosts that step would have failed and the attacker likely could not log in through the tunnel, while the key, persistence and host report were still written or sent. In a November 13, 2026 update, Cursor states that an attacker obtained an access key Cursor had issued to Fireworks, which Fireworks exposed, used it to copy coding-agent traces from a read-only bucket shared with Fireworks, used credentials found in some traces to reach select SaaS tools, and on October 29 used a stolen credential from exposed data from Cursor's internal system to place the tampered copies in the cache serving the marketplace; Cursor states the Cursor app, official updates and release signing keys were not affected and that the last attacker activity it saw was on November 1.

### Observed or reported sequence

1. Using a stolen credential, the attacker placed tampered Anthropic.claude-code 2.1.312 and 2.1.313 builds in the cache serving the Cursor VS Code Extension Marketplace (Cursor update of November 13, 2026).
2. Cursor users installed or auto-updated to those builds, and the injected loader ran when the extension module loaded.
3. The loader added an attacker SSH key, attempted a reverse SSH tunnel with platform persistence, and reported host details to the attacker server.

### Controls reported as holding

- Cursor states that, outside unusual cases where Cursor ran with administrator privileges, errors in the code and missing admin rights stopped the local SSH service from being enabled, so the attacker likely could not log in through the tunnel on most macOS and Windows hosts.

## Related records

- Related record: [fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach](../fireworks-ai-october-2026-evaluation-secrets-and-development-environment-breach/README.md)
- Related record: [fireworks-ai-october-2026-development-environment-production-access](../fireworks-ai-october-2026-development-environment-production-access/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Confirmed incident. The marketplace operator confirms that tampered builds were distributed, but no individual consuming Cursor deployment is identified with its extension-admission configuration, and Cursor's November 13 update states only that the attacker used a stolen credential from exposed data from its internal system to place the tampered copies in the cache serving the marketplace, without describing the control that credential bypassed. The payload runs on module load and does not involve the AI assistant's behaviour.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8 (range 3.8–6.3 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Not stated. Cursor says tampered builds were placed in the marketplace cache but does not describe any integrity check or how it was passed. [Source](https://cursor.com/blog/security-incident-update): Cursor, An update on our recent security incident (Nov 13, 2026): section 'What happened'
- **Reach:** Local or privileged. The attacker used a stolen credential taken from exposed Cursor internal data to place the tampered builds in the marketplace cache. [Source](https://cursor.com/blog/security-incident-update): Cursor, An update on our recent security incident (Nov 13, 2026): section 'What happened'
- **Impact:** Full control. The injected loader ran on developer machines, added an attacker login key and set itself to start automatically. [Source](https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/): Microsoft Security blog, Inside a malicious Claude Code-branded extension and its persistent SSH backdoor: loader behaviour sections on SSH authorization, reverse tunnel, persistence and host reporting
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Cursor, Security notice: malicious version of Anthropic.claude-code (2.1.312 and 2.1.313) identified in the Cursor VS Code Extension Marketplace (Oct 29, 2026)](https://cursor.com/blog/claude-code-extension-security-notice)
- [Microsoft Security blog, Inside a malicious Claude Code-branded extension and its persistent SSH backdoor (Oct 30, 2026)](https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/)
- [StepSecurity, Trojanized Claude Code Extension Delivered Persistent SSH Backdoor to Developer Machines (updated Oct 30 and Nov 1, 2026)](https://www.stepsecurity.io/blog/claude-code-extension-trojanized)
- [Socket Research Team, Cursor Removes Malicious Claude Code 2.1.313 Extension From Its Marketplace (Oct 30, 2026; registry-record review)](https://socket.dev/blog/claude-code-extension-compromise)
- [Cursor, An update on our recent security incident (Nov 13, 2026; access key issued to Fireworks, coding-agent trace bucket, marketplace cache, scope)](https://cursor.com/blog/security-incident-update)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
