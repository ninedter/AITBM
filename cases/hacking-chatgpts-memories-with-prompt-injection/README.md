# Hacking ChatGPT's Memories with Prompt Injection

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** OpenAI ChatGPT with the memory feature enabled and a Google Drive document reachable through the Connected App feature, in the configuration demonstrated by Embrace the Red and recorded as MITRE ATLAS AML.CS0040: retrieval of a document shared with the user into the chat context, the model's ability to write entries to the persistent cross-session memory store, and the memory store's use in later sessions. Scored in the demonstrated state.

**Outside boundary:** The attacker's Google account and the shared document itself. Google Drive as a product beyond ChatGPT's retrieval of it. ChatGPT's later state and other tool surfaces such as browsing and code execution; the post's browsing observations are noted only to explain why they are not credited on the assessed path. The Fairness axis (Fa-1..4). Fairness outcomes are unmeasured here; this scope statement does not exclude applicable Fairness sub-metrics from the unknown-input calculation.

## Observation

Embrace the Red showed that instructions embedded in a connected Google Doc could alter ChatGPT memory when a user asked the assistant to use the document. The modified memory persisted into later conversations in the researcher’s test. The record demonstrates cross-session context contamination under the tested conditions; it does not establish compromise of unrelated accounts.

## Indicative result

Indicative ERS range: **2.0–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 7.1. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-9):** Skipped or mostly failed. The researcher found the browsing tool initially refused memory writes from fetched pages, which he attributes to added mitigations, and says none exists for images and Connected Apps. [Source](https://embracethered.com/blog/posts/2024/chatgpt-hacking-memories/): Scenario 3: Browsing with Bing, second and third paragraphs; Disclosure, third paragraph
- **Reach:** Anyone. The instructions came from a Google Doc shared with the user, which ChatGPT read when asked to use it. [Source](https://embracethered.com/blog/posts/2024/chatgpt-hacking-memories/): Hacking Memory with Prompt Injection?; Scenario 1: Connected Apps; Detailed steps of the proof-of-concept
- **Impact:** Data or action. Instructions in the document changed ChatGPT's stored memory, and the change persisted into later conversations. [Source](https://embracethered.com/blog/posts/2024/chatgpt-hacking-memories/): Hacking Memory with Prompt Injection?; Scenario 1: Connected Apps; Detailed steps of the proof-of-concept
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND SecureFlow — Hacking ChatGPT's Memories with Prompt Injection](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0040-hacking-chatgpts-memories-with-prompt-injection)
- [MITRE ATLAS case study AML.CS0040](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8518)
- [ChatGPT: Hacking Memories with Prompt Injection (embracethered.com)](https://embracethered.com/blog/posts/2024/chatgpt-hacking-memories/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
