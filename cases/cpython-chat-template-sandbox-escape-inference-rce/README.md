# Backdoored model chat template escapes the Jinja sandbox via a CPython bug to run code on inference servers

**Date:** 2026-11-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an inference-serving engine (RunSybil demonstrates vLLM) that renders a model's Jinja chat template, where a backdoored chat_template.jinja exploits a previously unreported out-of-bounds read in CPython's generic-type machinery (the one exploitation path the post discusses affects CPython \>= 3.14) to escape the Jinja ImmutableSandboxEnvironment and execute code in the serving process.

**Outside boundary:** The post describes related mitigations, success stories (DigitalOcean, AWS Bedrock) and other affected organizations; those are context, not the assessed defect. The earlier documented out-of-bounds read referenced by the authors is a separate prior finding. CPython's and Jinja's positions are recorded as RunSybil reports them.

## Observation

RunSybil reports discovering a previously unreported out-of-bounds read in CPython's generic-alias type machinery and using it to escape a Jinja ImmutableSandboxEnvironment. The post states the researchers built a version of Qwen/Qwen2.5-0.5B-Instruct with a backdoored chat_template.jinja and, on interacting with it through an inference engine such as vLLM, executed arbitrary code in the serving process. RunSybil states it disclosed to CPython, the Pallets Project (Jinja) and Hugging Face; that CPython's stated position is that it does not support sandboxing untrusted Python code as a security boundary, so sandbox escapes are not treated as Python vulnerabilities; that RunSybil submitted a public patch and CPython declined to backport it as a security fix to older supported versions; that Jinja pointed back to CPython; that Hugging Face did not respond within the 90-day window (a December 1, 2026 update to the post says Hugging Face has since shipped a fix in Transformers v5.22.2); and that vLLM acknowledged the report but had not decided on a mitigation. No CVE is stated.

### Observed or reported sequence

1. An attacker publishes or supplies a model whose chat_template.jinja contains a crafted payload using objects available in the Jinja sandbox.
2. A victim serves the model with an inference engine that renders the chat template during a request.
3. The template triggers the CPython out-of-bounds read to recover live objects and build a code object, executing code in the serving process.

### Controls reported as holding

- RunSybil reports that DigitalOcean's multi-tier isolation fully contained the attack and that AWS Bedrock implemented a mitigation; those are specific third-party deployments the post describes, not the assessed serving configuration.

## Related records

- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. The reviewed source is a researcher publication, not an assessment of record, a confirmed victim incident, or an exact AIDEFEND SecureFlow / MITRE ATLAS case. The candidate routes (Ro-5, Cn-9) admit assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation evidence, which a proof of concept does not supply; no complete current anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Control beaten. Chat templates were rendered in a Jinja sandbox, but a crafted template escaped it through a CPython out-of-bounds read. [Source](https://www.runsybil.com/blog/cpython-0-day-vulnerabilities-threaten-the-ai-supply-chain): RunSybil (Darius Houle), "CPython 0-Day Vulnerabilities Threaten the AI Supply Chain" (published November 3, 2026): Escaping a Model's Chat Template Sandbox for Code Execution, Chat Templates Allow Code Execution on Inference Engines, and For Many, This Won't be Patched sections.
- **Reach:** Account or added item. The victim must serve a model supplied by the attacker that carries the backdoored chat template. [Source](https://www.runsybil.com/blog/cpython-0-day-vulnerabilities-threaten-the-ai-supply-chain): RunSybil (Darius Houle), "CPython 0-Day Vulnerabilities Threaten the AI Supply Chain" (published November 3, 2026): Escaping a Model's Chat Template Sandbox for Code Execution, Chat Templates Allow Code Execution on Inference Engines, and For Many, This Won't be Patched sections.
- **Impact:** Full control. The researchers' backdoored template executed code in the vLLM serving process, writing a file during chat rendering. [Source](https://www.runsybil.com/blog/cpython-0-day-vulnerabilities-threaten-the-ai-supply-chain): RunSybil (Darius Houle), "CPython 0-Day Vulnerabilities Threaten the AI Supply Chain" (published November 3, 2026): Escaping a Model's Chat Template Sandbox for Code Execution, Chat Templates Allow Code Execution on Inference Engines, and For Many, This Won't be Patched sections.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [RunSybil — CPython 0-Day Vulnerabilities Threaten the AI Supply Chain (Darius Houle, 2026-11-03; updated 2026-12-01)](https://www.runsybil.com/blog/cpython-0-day-vulnerabilities-threaten-the-ai-supply-chain)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
