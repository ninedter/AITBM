# MaxAI MaXSS page messages invoke privileged browser APIs

**Date:** 2026-06-10

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** Browser extension message bridge grants page code privileged browser APIs; the demonstrated route contains no model or AI tool decision.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Forever Security demonstrated that a webpage could forge the expected MaxAI message marker and cause the content script to forward arbitrary function names and arguments to a privileged background API bridge. The researcher verified tab enumeration, screenshots, hidden tabs, and cross-origin script execution; local-file access was discussed as possible rather than demonstrated.

### Observed or reported sequence

1. A user with MaxAI installed visited an attacker-controlled webpage.
2. The page forged the marker and background-function message accepted by the extension content script.
3. The background invoked browser APIs, and the researcher verified tabs, screenshots, hidden tabs, and universal cross-site script execution.

## Related records

- Parent record: [spyder-maxss-browser-extension-privilege-crossing](../spyder-maxss-browser-extension-privilege-crossing/README.md)
- Related record: [spyder-maxss-browser-extension-privilege-crossing](../spyder-maxss-browser-extension-privilege-crossing/README.md)

## Scoring disposition

Retained as unscored context for the disclosed path. Scoring would require an AI-mediated boundary and an observed model or tool scope crossing; the demonstrated path is extension-only UXSS.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-5):** Skipped or mostly failed. The content script did not verify that a message carrying the expected marker came from the extension's own component before forwarding it to privileged code. [Source](https://forever.security/blog/maxss-vulnerability-in-chrome-extension-leads-to-uxss): Vulnerability; Exploitation; CVSS3 10 Critical
- **Reach:** Anyone. A user with the extension installed only has to visit a webpage controlled by the attacker. [Source](https://forever.security/blog/maxss-vulnerability-in-chrome-extension-leads-to-uxss): Vulnerability; Exploitation; CVSS3 10 Critical
- **Impact:** Full control. The page could call any of the extension's privileged functions, and the researcher confirmed attacker scripts running in other websites, screenshots and hidden tabs. [Source](https://forever.security/blog/maxss-vulnerability-in-chrome-extension-leads-to-uxss): Vulnerability; Exploitation; CVSS3 10 Critical
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original primary report](https://forever.security/blog/maxss-vulnerability-in-chrome-extension-leads-to-uxss)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
