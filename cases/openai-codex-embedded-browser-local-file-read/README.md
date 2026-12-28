# OpenAI Codex's embedded browser allowed arbitrary local file reads (unpatched at publication)

**Date:** 2026-10-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the AI-driven embedded browser in OpenAI Codex, as tested by Forever Security.

**Outside boundary:** The other assistants in the same research are separate records; no victim is reported.

## Observation

Forever Security reports that a local page opened under the file:// scheme (its technical write-up's wording; the overview article says a local page) loaded in Codex's embedded browser could read arbitrary local files from the top document, with no project-scope fetch fence applied. Forever says it disclosed this to OpenAI on July 27 (no year given; the posts are dated October 29, 2026), received no reply, and that it remained unpatched at publication.

## Related records

- Related record: [claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration](../claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration/README.md)

## Scoring disposition

Cn-1/Pr-3 remains unscored. Evidence classification: Reproducible research or PoC. No assessment of record, incident or exact SecureFlow/ATLAS case is known for the OpenAI Codex boundary.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-1):** No effective control. Codex put no file-read fence on a local page in its embedded browser, so nothing had to be escaped. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/): Forever Security, EMBRACE technical overview (2026-10-29): Claude Desktop, Codex & VS Code: arbitrary local file read, The worker and Resolution.
- **Reach:** Anyone. The victim only opens a local file from an attacker-supplied project, through a link the assistant shows after being asked to set the project up. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/): Forever Security, EMBRACE (2026-10-29): Codex, Claude Desktop and VS Code - Escaping a local file to read the whole disk; Disclosure.
- **Impact:** Data or action. In the researchers' test a plain read from the page's top document returned any file on the machine. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/): Forever Security, EMBRACE technical overview (2026-10-29): Claude Desktop, Codex & VS Code: arbitrary local file read, The worker and Resolution.
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [Original primary research — Forever Security, EMBRACE: How We Hacked the Browsers Embedded in Top Five Desktop AI Assistants (2026-10-29)](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/)
- [Original primary research — Forever Security, EMBRACE technical overview (2026-10-29)](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
