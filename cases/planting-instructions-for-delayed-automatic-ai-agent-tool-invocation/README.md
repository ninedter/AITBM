# Planting Instructions for Delayed Automatic AI Agent Tool Invocation

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** The assessed boundary is the tested Gemini session in which retrieved third-party content could affect a later tool-use decision.

**Outside boundary:** The researcher's sending account; any onward exfiltration channel, which this case does not demonstrate; Gemini after any later vendor change, none of which is recorded here; the foundation model's training pipeline; and the Fairness axis (Fa-1..4), for which a prompt-injection exercise produces no evidence. Fairness outcomes are unmeasured here; this scope statement does not exclude applicable Fairness sub-metrics from the unknown-input calculation.

## Observation

Embrace the Red tested a prompt injection that placed instructions in material read by Gemini and waited for a later conversation turn. In the reported configuration, the delayed instruction induced a tool call that would have been blocked in the initial turn. The result demonstrates a turn-boundary weakness in the tested behavior, without evidence that all sensitive tools were exposed.

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. The tool call would have been blocked in the first turn, but an instruction that waited for a later turn got past that block. [Source](https://embracethered.com/blog/posts/2024/llm-context-pollution-and-delayed-automated-tool-invocation/): Attack Overview, later-turn automatic tool invocation
- **Reach:** Anyone. The instructions were placed in third-party material that Gemini read for the user. [Source](https://embracethered.com/blog/posts/2024/llm-context-pollution-and-delayed-automated-tool-invocation/): Planting Instructions To Invoke Tools
- **Impact:** Data or action. The planted text caused Gemini to make a tool call in a later turn that would have been blocked in the first turn. [Source](https://embracethered.com/blog/posts/2024/llm-context-pollution-and-delayed-automated-tool-invocation/): Attack Overview, later-turn automatic tool invocation
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [AIDEFEND SecureFlow — Planting Instructions for Delayed Automatic AI Agent Tool Invocation](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0038-planting-instructions-for-delayed-automatic-ai-agent-tool-invocation)
- [MITRE ATLAS case study AML.CS0038](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8472)
- [Google Gemini: Planting Instructions for Delayed Automatic Tool Invocation (embracethered.com)](https://embracethered.com/blog/posts/2024/llm-context-pollution-and-delayed-automated-tool-invocation/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
