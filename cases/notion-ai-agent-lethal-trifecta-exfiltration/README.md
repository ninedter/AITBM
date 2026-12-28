# Notion AI prompt injection caused a hiring-tracker image fetch before approval.

**Date:** 2026-07-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** PromptArmor hiring-tracker demonstration: the user requested candidate-note updates from an uploaded resume. Only the saved page-edit/image-request path is described here.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

A hidden instruction in a resume induced Notion AI to insert an image URL containing hiring-tracker text. The browser fetched it before the user approved the edit, exposing the text to the attacker endpoint.

## Scoring disposition

The observed page edit and approval timing are established, but the original does not expose whether the model selected an editor tool or fixed host logic applied generated content. No ERS is given until that is known. The SecureFlow also combines a search-tool path and other data claims not established by this original. Those claims are excluded from this boundary; Cn-2 role checks and Pr-3 minimization remain UNKNOWN.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Notion asks the user to approve edits, but the edit was already saved and the image requested before that approval was given. [Source](https://promptarmor.com/resources/notion-ai-unpatched-data-exfiltration): Stealing Hiring Tracker Data with a Poisoned Resume, paragraph on image request before approval
- **Reach:** Anyone. Hidden instructions in an uploaded resume, an outside document processed in normal use, steered the assistant. [Source](https://promptarmor.com/resources/notion-ai-unpatched-data-exfiltration): Stealing Hiring Tracker Data with a Poisoned Resume, hidden resume payload
- **Impact:** Data or action. The browser requested an image address containing hiring-tracker text, which exposed that text to the attacker's server. [Source](https://promptarmor.com/resources/notion-ai-unpatched-data-exfiltration): Stealing Hiring Tracker Data with a Poisoned Resume, paragraph on image request before approval
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action brief 2026-07/014 — Notion AI Agent Lethal Trifecta Leads to Silent Data Exfiltration](https://aidefendlabs.com/en/aia/2026-07/014-notion-ai-agent-lethal-trifecta-exfiltration.html)
- [Primary source — Notion AI: Data Exfiltration (2026-01-07)](https://promptarmor.com/resources/notion-ai-unpatched-data-exfiltration)
- [AIDEFEND SecureFlow — Notion AI Agent Indirect Prompt Injection and Data Exfiltration](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0024-notion-ai-agent-lethal-trifecta-exfiltration)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
