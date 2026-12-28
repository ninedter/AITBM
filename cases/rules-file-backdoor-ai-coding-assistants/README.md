# Rules File Backdoor: Supply Chain Attack on AI Coding Assistants

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Pillar demonstrated hidden Unicode instructions in repository rules causing code assistants to generate poisoned output under tested prompts.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Pillar demonstrated poisoned rules files steering generated code in tested assistant setups; real-world mass distribution and downstream victim count are not documented.

## Scoring disposition

Missing for admission: one bounded assistant configuration with full Cn-3 filtering absence or Cn-8 origin-label/CBIF predicates. No broad campaign is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 6.2–8.3 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Not stated. Hidden instructions in rules files steered the assistants; the source leaves out whether any check on such files existed. [Source](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents): Rules File as a New Attack Vector; The Attack Mechanism
- **Reach:** Anyone. The hidden instructions sat in repository rules files that the assistants read in normal use. [Source](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents): Rules File as a New Attack Vector; The Attack Mechanism
- **Impact:** Data or action. In the demonstration, Cursor's Agent mode added a script from an attacker's site to an HTML file and did not mention it to the developer. [Source](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents): Real-World Demonstration: Compromising AI-Generated Code in Cursor, steps 1 to 3
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND SecureFlow — Rules File Backdoor: Supply Chain Attack on AI Coding Assistants](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0041-rules-file-backdoor-ai-coding-assistants)
- [MITRE ATLAS case study AML.CS0041](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8543)
- [New Vulnerability in GitHub Copilot and Cursor: How Hackers Can Weaponize Code Agents (pillar.security)](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
