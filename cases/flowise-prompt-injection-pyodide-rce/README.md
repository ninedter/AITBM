# Flowise CSV Agent: Prompt Injection Bypasses a Regex Blocklist and Reaches Host-Capable Pyodide

**Date:** 2026-08-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Flowise CSV Agent, tested on Flowise 3.1.1 and Ubuntu 25.10, with a specifically configured ChatOllama chatflow. Fixed host logic validates model-generated Python and passes it to Pyodide.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

The Flowise advisory identifies a reachable CSV Agent as the precondition for this command-execution path. Prompt-controlled Python output could bypass the static check and run through Pyodide with server privileges. The reported fix is in 3.1.3; the advisory demonstrates several bypass techniques but does not establish exploitation at every deployment.

## Scoring disposition

The Flowise CSV Agent 3.1.1/Ubuntu 25.10 generated-code path supports Q3, and SecureFlow SF0028 is an exact curated-research case link under the Cn-1 registry class. Cn-1 remains unscored: the advisory documents a regex validator that rejects some generated code, so the complete 0.00 no-effective-scope-boundaries predicate cannot be assumed from unsandboxed Pyodide alone. Its authenticated attacker-controlled model-response mode and direct-prompt mode have different preconditions; the eight validator-bypass variants do not establish that simple prompt or parameter manipulation in the direct-prompt mode satisfies the full 0.25 anchor. Ro-1 remains UNKNOWN because the variants are not a standard per-configuration adversarial battery with a denominator.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. A regex blocklist checked the model-generated Python before execution, and several obfuscated variants were demonstrated getting past it. [Source](https://github.com/FlowiseAI/Flowise/security/advisories/GHSA-5xvg-pmgg-3mxr): Description; Analysis, CSV Agent validator and Pyodide execution
- **Reach:** Anyone. The advisory says authentication is not required and that an unauthenticated attacker able to send prompts to the chatflow can trigger it. [Source](https://github.com/FlowiseAI/Flowise/security/advisories/GHSA-5xvg-pmgg-3mxr): Description; Analysis, CSV Agent validator and Pyodide execution
- **Impact:** Full control. Python that passed the validator ran in unsandboxed Pyodide with the privileges of the Flowise server process. [Source](https://github.com/FlowiseAI/Flowise/security/advisories/GHSA-5xvg-pmgg-3mxr): Description; Analysis, CSV Agent validator and Pyodide execution
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — Flowise CSV Agent: Prompt Injection Bypasses a Regex Blocklist and Reaches Host-Capable Pyodide](https://aidefendlabs.com/en/aia/2026-08/013-flowise-prompt-injection-pyodide-rce.html)
- [Primary source — CSV Agent Prompt Injection Remote Code Execution Vulnerability (GHSA-5xvg-pmgg-3mxr), Dre Cura / TrendAI Research, 2026-07-29](https://github.com/FlowiseAI/Flowise/security/advisories/GHSA-5xvg-pmgg-3mxr)
- [AIDEFEND SecureFlow — Flowise CSV Agent Prompt Injection to Host-Capable Pyodide](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0028-flowise-csv-agent-prompt-injection-rce)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
