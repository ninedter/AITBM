# langchain-sandbox, an archived LangChain package for running agent-generated Python in Pyodide and Deno, left a ctypes path to system() that Cyera reports was outside Deno's allow_run setting

**Date:** 2026-08-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Python package langchain-sandbox (last release 0.0.6, 2025-05-21), whose PyodideSandbox and PyodideSandboxTool start a Deno process that runs submitted Python in Pyodide. The attacker is anyone who can influence the code an agent submits. Cyera states neither the package version nor the Deno permissions used in its test. No deployment is identified.

**Outside boundary:** Cyera's results for the other six products are outside this record, and the CVE numbers and scores on its page belong to other products. This is not the main LangChain package, and Cyera notes that not every LangChain deployment used it. What the call to system() did on the host is not shown. No exploitation or victim is reported, and the published payload was not independently run.

## Observation

Cyera Research (Vladimir Tokarev and Saar Pearl; published 2026-08-07, for a DEF CON 34 talk) examined seven products that run Python in Pyodide, a build of CPython for WebAssembly, and reports that Python's ctypes module could reach functions that Emscripten exports. One of the seven is langchain-sandbox, which Cyera describes as a separate package for code execution in LangChain-style applications. It ran Pyodide inside Deno and let developers set Deno's permissions. Cyera states that the tested implementation still exposed a ctypes path to system() and publishes a three-line payload that loads the program's own symbol table and calls system() with the id command. According to Cyera, the call used Emscripten's emulation of system calls instead of Deno's Command API and therefore was not governed by the allow_run setting. Cyera does not show the output or say what the call reached on the host. The archived source describes the package as a secure runtime for untrusted Python, keeps all permissions off by default apart from access to its node_modules directory, and lists preventing subprocess execution among the controls. Its JavaScript part loads Pyodide with only output handlers set. The repository was archived on 2026-01-14 after a README notice that the package is no longer maintained and is not recommended for production use. Cyera says the archiving followed its disclosure; the notice gives no security reason.

### Observed or reported sequence

1. A developer gives an agent the langchain-sandbox tool, and prompt-injected or otherwise influenced input shapes the Python the agent submits.
2. The Python loads the Pyodide program's symbol table through ctypes and finds the exported system() function.
3. The code calls system(). Cyera states that Deno's allow_run setting did not govern this call; what it reached on the host is not shown.

### Controls reported as holding

- None observed on the reported path. Deno's permission flags were the package's outer limit, and Cyera states that allow_run did not govern the call; it does not report on the other flags. The README's advice against production use is guidance, not a control.

## Related records

- Related record: [smolagents-wasmexecutor-model-written-python-escapes-pyodide-through-ctypes-into-deno-host-cyera-2026](../smolagents-wasmexecutor-model-written-python-escapes-pyodide-through-ctypes-into-deno-host-cyera-2026/README.md)
- Related record: [cohere-terrarium-pyodide-sandbox-ctypes-and-prototype-chain-host-escapes-cve-2026-5752](../cohere-terrarium-pyodide-sandbox-ctypes-and-prototype-chain-host-escapes-cve-2026-5752/README.md)
- Related record: [prefab-ui-generative-ui-pyodide-deno-sandbox-escape-cve-2026-120338](../prefab-ui-generative-ui-pyodide-deno-sandbox-escape-cve-2026-120338/README.md)
- Related record: [flowise-prompt-injection-pyodide-rce](../flowise-prompt-injection-pyodide-rce/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. Cyera Research's study of seven products that run Python in Pyodide (published 2026-08-07) reports that langchain-sandbox, a separate LangChain package for running generated Python in Pyodide inside Deno, still exposed a path through Python's ctypes module to the system() function. Cyera states that this call used Emscripten's emulation of system calls and so was not governed by Deno's allow_run setting, which the package offered to prevent subprocess execution. The published payload calls system() with the id command, but Cyera does not publish its output, the tested version or the Deno permissions used, so this record does not treat it as proof that a command ran on the host. The repository was archived on 2026-01-14 with a notice against production use, and no fix, CVE or maintainer statement about this finding was found. The case is in scope because the package is offered as a code-execution tool for agents and the source places code influenced by a model on the path. The sandbox limit is routed to Cn-1, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms langchain-sandbox, Pyodide, ctypes and Emscripten; the Pyodide entries there concern Flowise. That keyword search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a research demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.3** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The ctypes call to system() used Emscripten's own path and not Deno's Command API, so the allow_run setting never applied to it. [Source](https://www.cyera.com/research/sandcastles-not-sandboxes-how-one-architectural-flaw-exposed-seven-products): Case Studies, Deno Targets, section 'langchain-sandbox'
- **Reach:** Account or added item. The path is taken by Python code that an agent or application submits to run inside the sandbox. [Source](https://www.cyera.com/research/sandcastles-not-sandboxes-how-one-architectural-flaw-exposed-seven-products): Case Studies, Deno Targets, section 'langchain-sandbox'
- **Impact:** Minor. Cyera publishes a payload that calls system() but shows no output and does not say what the call did on the host. [Source](https://www.cyera.com/research/sandcastles-not-sandboxes-how-one-architectural-flaw-exposed-seven-products): Case Studies, Deno Targets, section 'langchain-sandbox'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Cyera Research — Sandcastles, Not Sandboxes: How One Architectural Flaw Exposed Seven Products (Vladimir Tokarev and Saar Pearl, published 2026-08-07)](https://www.cyera.com/research/sandcastles-not-sandboxes-how-one-architectural-flaw-exposed-seven-products)
- [langchain-ai/langchain-sandbox repository and README (archived 2026-01-14)](https://github.com/langchain-ai/langchain-sandbox)
- [langchain-sandbox source at the final commit fac037c — libs/sandbox-py/langchain_sandbox/pyodide.py (Deno permissions and tool description)](https://github.com/langchain-ai/langchain-sandbox/blob/fac037cb46cac3d60aa370feeb1e1f68a1ed91fa/libs/sandbox-py/langchain_sandbox/pyodide.py)
- [langchain-sandbox source at the final commit fac037c — libs/pyodide-sandbox-js/main.ts (loading of Pyodide)](https://github.com/langchain-ai/langchain-sandbox/blob/fac037cb46cac3d60aa370feeb1e1f68a1ed91fa/libs/pyodide-sandbox-js/main.ts)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
