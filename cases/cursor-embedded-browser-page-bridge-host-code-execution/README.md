# Cursor's embedded browser let a web page reach host code execution (Forever, patched)

**Date:** 2026-10-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the AI-driven embedded browser in Cursor, as tested by Forever Security.

**Outside boundary:** The other assistants in the same research are separate records; no victim is reported.

## Observation

Forever Security reports that Cursor's integrated browser exposed a channel from page script to the surrounding app, so prompt-injected web content could reach code execution on the host after one user approval, a single Enter on the agent's run card. Forever says it disclosed this to Cursor on September 10 and that it was silently patched on October 1 (the posts give no year for either date; they are dated October 29, 2026).

## Related records

- Related record: [claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration](../claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration/README.md)

## Scoring disposition

Cn-8/Cn-1 remains unscored. Evidence classification: Reproducible research or PoC. No assessment of record, incident or exact SecureFlow/ATLAS case exists for the Cursor boundary.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. Cursor's sandbox blocked the injected install command, but the agent then cancelled the sandbox on its own, without the page asking, and the retry ran with full privileges. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/): Forever Security, EMBRACE technical overview (2026-10-29): Cursor - prompt injection to host code execution, The sandbox.
- **Reach:** Anyone. Scripts on any web page, from any origin, could use the browser bridge without a user gesture. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/): Forever Security, EMBRACE technical overview (2026-10-29): Cursor: prompt injection to host code execution, The bridge.
- **Impact:** Full control. In the researchers' test, a booby-trapped page led the agent to run code on the host. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/): Forever Security, EMBRACE (2026-10-29): Cursor - Escaping the browser to compromise the host; Disclosure.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary research — Forever Security, EMBRACE: How We Hacked the Browsers Embedded in Top Five Desktop AI Assistants (2026-10-29)](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/)
- [Original primary research — Forever Security, EMBRACE technical overview (2026-10-29)](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
