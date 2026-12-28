# Copilot for Word Turned a Hidden Prompt into a Document-Borne AI Worm

**Date:** 2026-08-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Copilot for Word processes an attacker-edited source document and generates or edits a follow-on document.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

A researcher inserted visually hidden instructions into a Word file used by Copilot. The demonstration changed figures in a generated document and carried the hidden instruction into that output. When that output was used as a source for a second document, without the original file, the attack ran again. The report does not show autonomous spread outside that document workflow.

## Scoring disposition

Not scored: the source does not say how Copilot separates file text from instructions, how it checks the text it saves, or how many tries worked.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. Microsoft's first mitigation stopped the original prompt wording, but a new hidden prompt still worked with all current mitigations deployed. [Source](https://enklypesalt.com/posts/context-collapse-part3-ai-worming-through-word/): Disclosure timeline (2026-04-03 to 2026-07-28); Mitigating the vulnerabilities.
- **Reach:** Anyone. The attacker only needs to share a prepared Word file, which the victim attaches or Copilot itself finds in the victim's OneDrive. [Source](https://enklypesalt.com/posts/context-collapse-part3-ai-worming-through-word/): Threat model; Crossing the trust boundary in Word, introduction and Stage 1 (Figure 5).
- **Impact:** Data or action. Copilot changed financial figures in the generated document and copied the hidden instruction into it. [Source](https://enklypesalt.com/posts/context-collapse-part3-ai-worming-through-word/): Security boundary and observed behavior; Crossing the trust boundary in Word: Stage 2 and Impact
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND in Action — Copilot for Word Turned a Hidden Prompt into a Document-Borne AI Worm](https://aidefendlabs.com/en/aia/2026-08/019-copilot-word-hidden-prompt-document-worm.html)
- [Primary source — Context Collapse, Part 3: AI Worming through Word (Håkon Måløy, 2026-07-28)](https://enklypesalt.com/posts/context-collapse-part3-ai-worming-through-word/)
- [AIDEFEND SecureFlow — Copilot for Word Hidden-Prompt Document Worm](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0033-copilot-word-document-ai-worm)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
