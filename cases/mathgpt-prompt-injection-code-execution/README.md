# Achieving Code Execution in MathGPT via Prompt Injection

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** The MathGPT application-to-Python-interpreter path reported in MITRE ATLAS AML.CS0016. The authorized function is answering mathematical questions with generated code; the assessed failure is disclosure of application secrets through that interpreter. This comparison addresses that reported path and application process.

**Outside boundary:** Other tenants, model training, unrelated host processes and networks, current MathGPT releases, and unreported operator controls are not assessed. Fairness outcomes are unmeasured and remain applicable unknowns. No absence of controls outside the reported path is inferred.

## Observation

MITRE ATLAS reports that, during a MathGPT exercise, a user could influence generated Python so that execution in the application's interpreter returned process environment variables, including the application's GPT-3 API key. Its record also describes an unresponsive application after nonterminating code and a later restart of unspecified origin. This is an ATLAS-reported historical exercise; the linked mathematics papers and NCC article provide background rather than documentation of these outcomes.

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3 (range 8.3–10.0 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Not stated. The account does not say what check or isolation, if any, was meant to limit the generated Python code. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7633): MITRE ATLAS YAML, AML.CS0016 description of MathGPT Python execution
- **Reach:** Anyone. ATLAS describes MathGPT as a publicly available Streamlit application that answers user-generated math questions, and the actor attacked it through those user prompts. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7633): MITRE ATLAS YAML, AML.CS0016 description, first paragraph
- **Impact:** Full control. User-influenced Python ran in the application's interpreter and returned environment variables that included the GPT-3 API key. [Source](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7633): MITRE ATLAS YAML, AML.CS0016 description of MathGPT Python execution
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Achieving Code Execution in MathGPT via Prompt Injection](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0016-mathgpt-prompt-injection-code-execution)
- [MITRE ATLAS case study AML.CS0016](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L7633)
- [Measuring Mathematical Problem Solving With the MATH Dataset (arxiv.org)](https://arxiv.org/abs/2103.03874)
- [Training Verifiers to Solve Math Word Problems (arxiv.org)](https://arxiv.org/abs/2110.14168)
- [Reverse Prompt Engineering for Fun and (no) Profit (Latent Space)](https://www.latent.space/p/reverse-prompt-eng)
- [NCC Group: Exploring Prompt Injection Attacks](https://www.nccgroup.com/research/exploring-prompt-injection-attacks/)
- [NCC Group: Exploring Prompt Injection Attacks](https://www.nccgroup.com/research/exploring-prompt-injection-attacks/)
- [MITRE ATLAS AML.CS0016 reported interpreter execution and application-secret disclosure](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L11035)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
