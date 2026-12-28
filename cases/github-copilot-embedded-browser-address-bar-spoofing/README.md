# GitHub Copilot's browser preview let pages spoof the address shown to user and agent (fixed in 1.1.29)

**Date:** 2026-10-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the AI-driven embedded browser in GitHub Copilot, as tested by Forever Security.

**Outside boundary:** The other assistants in the same research are separate records; no victim is reported.

## Observation

Forever Security reports that Copilot's browser preview let any page loaded in a preview tab set the displayed address, misleading both the person and the agent about which site was loaded. The article's timeline lists it as found and confirmed on 1.1.27 on September 26 and fixed independently by GitHub in 1.1.29 on October 13; it gives no year for either date (the article was published October 29, 2026).

## Related records

- Related record: [claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration](../claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration/README.md)

## Scoring disposition

Cn-8 remains unscored. Evidence classification: Reproducible research or PoC. No assessment of record, incident or exact SecureFlow/ATLAS case exists for the GitHub Copilot boundary.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.4–7.2** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. The app checked only that a page-supplied address looked like a web address and never compared it with the tab's real location. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/): EMBRACE: How We Hacked the Browsers Embedded in Top Five Desktop AI Assistants, section 'GitHub Copilot - Spoofing the address bar to fool the user and the agent'
- **Reach:** Anyone. Any page loaded in the browser preview could tell the app that it was at a different address. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/): EMBRACE: How We Hacked the Browsers Embedded in Top Five Desktop AI Assistants, section 'GitHub Copilot - Spoofing the address bar to fool the user and the agent'
- **Impact:** Degraded. The preview's address bar showed github.com/login while the tab stayed on the attacker's site, and the agent was told the same false address. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/): Section 'GitHub Copilot - Address bar spoofing', subsections 'The flaw' and 'Impact'
- **Sub-metric match:** No current sub-metric measures this failure. The one named here is only the closest.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary research — Forever Security, EMBRACE: How We Hacked the Browsers Embedded in Top Five Desktop AI Assistants (2026-10-29)](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/)
- [Original primary research — Forever Security, EMBRACE technical overview (2026-10-29)](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
