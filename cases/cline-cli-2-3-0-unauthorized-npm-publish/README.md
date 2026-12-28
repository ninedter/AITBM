# Unauthorized Cline CLI 2.3.0 npm publish adds a global openclaw install

**Date:** 2026-02-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Cline CLI cline@2.3.0 on npm, published on February 17, 2026 at 3:26 AM PT with a compromised publish token; package.json gained a postinstall script running npm install -g openclaw@latest, and dist/cli.mjs was otherwise identical to 2.2.3.

**Outside boundary:** The Cline VS Code extension and JetBrains plugin, which the maintainer states were not affected, and the issue-triage prompt-injection research path (separate record) are outside scope. The maintainer advisory does not attribute the token compromise to the triage workflow; the researcher's statement that a different actor reused his proof of concept is not adopted as causation. Cline's February 24, 2026 post-mortem includes that workflow in its account of how the event happened, but it presents the route to the publication secrets as something an attacker could do and does not state how or when the third party obtained the token, so the two records stay separate.

## Observation

Cline's advisory confirms that an unauthorized party used a compromised npm publish token to publish cline@2.3.0 on February 17, 2026. The only modification was a postinstall script that globally installs openclaw, which the advisory describes as a legitimate open-source package. Version 2.4.0 was published and 2.3.0 deprecated the same day, the token was revoked, and npm publishing moved to OIDC provenance. Cline's post-mortem (published February 24, 2026) states that its issue-triage workflow, added on December 21, 2025, let any GitHub user open an issue that Claude would analyze with shell access, and that the workflow shared a cache scope with the nightly release workflow, which had access to publication secrets. It states that within 30 minutes of the public disclosure on February 9, 2026 the vulnerable workflows were removed and credential rotation began, but the wrong npm token was deleted while the exposed one stayed active; npm's organization-level token page showed no active tokens. A third party used the still-active token on February 17. Cline states that its audit of releases from December 21, 2025 through February 17, 2026 found no unauthorized version on the VS Code Marketplace, OpenVSX or JetBrains Marketplace. The post-mortem does not state how or when the third party obtained the token.

## Related records

- Related record: [cline-issue-triage-prompt-injection-cache-poisoning](../cline-issue-triage-prompt-injection-cache-poisoning/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Confirmed incident. The maintainer confirms the unauthorized publish, but the event concerns the vendor's own publishing token; no consuming AI deployment that admitted cline@2.3.0 is identified with its admission controls, and the advisory does not state how the token was obtained. Cline's post-mortem (published February 24, 2026) adds that a mistaken credential rotation on February 9 left the exposed token active and describes the issue-triage workflow as the underlying vulnerability, but it does not state how or when the third party obtained the token, and it identifies no consuming deployment.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. When Cline replaced its publishing credentials on February 9, the wrong npm token was deleted and the exposed one stayed active; on February 17 that token was used to publish cline@2.3.0. [Source](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm): Section 'How did it happen?', paragraph beginning 'Security researcher Adnan Khan identified this vulnerability' and the paragraph after it
- **Reach:** Local or privileged. The unauthorized party used Cline's own npm publish token, a release credential that was still active. Cline describes a route to the token but does not confirm that the party used it. [Source](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm): First paragraph ('used a compromised npm publish token'); section 'How did it happen?', the cache poisoning paragraph and the paragraph beginning 'On February 17'
- **Impact:** Full control. The attacker added an install script to cline@2.3.0. It ran on the machines of people who installed that version and globally installed openclaw, a legitimate open-source package, without authorization. [Source](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm): Sections 'What was in cline@2.3.0?' and 'What was affected?' ('Users who installed this version had openclaw globally installed on their machine')
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Cline security advisory GHSA-9ppg-jx86-fqw7, Unauthorized npm publish of Cline CLI cline@2.3.0 (2026-02-17)](https://github.com/cline/cline/security/advisories/GHSA-9ppg-jx86-fqw7)
- [Adnan Khan, Clinejection — post-publication timeline quoting Cline's February 17 statement (researcher account)](https://adnanthekhan.com/posts/clinejection/)
- [Cline, Post-mortem: Unauthorized Cline CLI npm publish on February 17, 2026 (maintainer post-mortem, published 2026-02-24)](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
