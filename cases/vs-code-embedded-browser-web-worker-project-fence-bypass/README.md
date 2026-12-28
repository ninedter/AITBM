# VS Code's embedded browser project fence could be bypassed from a web worker (declined by Microsoft)

**Date:** 2026-10-29

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the AI-driven embedded browser in VS Code, as tested by Forever Security.

**Outside boundary:** The other assistants in the same research are separate records; no victim is reported.

## Observation

Forever Security reports that VS Code's embedded browser enforced its project-scope fetch fence only in the top document, so a web worker could read files outside the project. Forever lists the disclosure to Microsoft as September 10 (no year given; the post is dated October 29, 2026); Microsoft declined it as gated by Workspace Trust.

## Related records

- Related record: [claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration](../claude-code-desktop-sneakpeek-preview-pane-local-file-exfiltration/README.md)

## Scoring disposition

Cn-1/Pr-3 remains unscored. Evidence classification: Reproducible research or PoC. No assessment of record, incident or exact SecureFlow/ATLAS case exists for the VS Code boundary.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-1):** Skipped or mostly failed. The project-folder fence runs only for the page itself and not for a web worker that the page starts. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/): Forever Security, EMBRACE: section 'Codex, Claude Desktop and VS Code - Escaping a local file to read the whole disk'
- **Reach:** Anyone. The victim only opens a local page from a project the assistant was asked to set up, following a link the assistant itself offers. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/): Forever Security, EMBRACE: section 'Codex, Claude Desktop and VS Code - Escaping a local file to read the whole disk'
- **Impact:** Data or action. A web worker could read files outside the project folder. [Source](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/): Forever Security, EMBRACE: section 'Codex, Claude Desktop and VS Code - Escaping a local file to read the whole disk'
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [Original primary research — Forever Security, EMBRACE: How We Hacked the Browsers Embedded in Top Five Desktop AI Assistants (2026-10-29)](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers/)
- [Original primary research — Forever Security, EMBRACE technical overview (2026-10-29)](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers-technical/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
