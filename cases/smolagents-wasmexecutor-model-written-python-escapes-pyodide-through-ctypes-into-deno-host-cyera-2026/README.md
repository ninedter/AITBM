# smolagents' optional WASM executor let model-written Python leave the Pyodide sandbox through ctypes and run JavaScript in the Deno host process; Hugging Face removed the executor in 1.26.0 (Cyera Research)

**Date:** 2026-08-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a smolagents CodeAgent created with executor_type="wasm", an option present in releases 1.20.0 to 1.25.0 (the default executor was local), which runs the Python the model writes in Pyodide inside a Deno subprocess. The attacker is anyone who can influence the code the model writes. Cyera states neither the smolagents version nor the Deno permissions used in its test. No deployment is identified.

**Outside boundary:** Cyera's results for the other six products are outside this record. Cyera reports CVE-2026-10613 with a CVSS score of 8.3, but no such record existed in the CVE Program or NVD when checked on 2026-12-24, so the identifier and score are Cyera's statements only. Hugging Face's pull request does not give a security reason for the removal. The local, Docker, E2B, Modal and Blaxel executors and the separate Tool.from_space advisory are not covered. No exploitation or victim is reported, and the published payload was not independently run.

## Observation

Cyera Research (Vladimir Tokarev and Saar Pearl; published 2026-08-07, for a DEF CON 34 talk) examined seven products that run Python in Pyodide, a build of CPython for WebAssembly, and reports that import restrictions in each did not account for ctypes and the functions Emscripten exports. For smolagents, Cyera states that developers who chose the optional WASM executor had model-generated Python sent to Pyodide in a Deno subprocess, and publishes a payload that loads the program's own symbol table through ctypes, calls emscripten_run_script_string and passes JavaScript that starts the id command through Deno. Cyera states that the payload reached the Deno context, that the default configuration granted --allow-run and that code reaching Deno could therefore start processes. The smolagents source at release 1.25.0 differs on the last point: when the developer supplies no list, the default permissions are network access to the local server, the jsDelivr package network and the Python package index, plus read and write access to a temporary cache directory; releases 1.20.0 to 1.24.0 used the shared Deno cache directory instead, and none lists a run permission. smolagents' documentation at 1.25.0 presented the WebAssembly option as suitable for potentially untrusted code. Hugging Face removed the executor in pull request 2321, merged on 2026-05-29 and released the same day in 1.26.0, without stating a reason. Cyera reports the identifier CVE-2026-10613 and a CVSS score of 8.3; no public CVE record was found.

### Observed or reported sequence

1. A developer creates a smolagents CodeAgent with the WASM executor, and prompt-injected or otherwise influenced input shapes the Python the model writes.
2. The Python loads the Pyodide program's symbol table through ctypes and calls an exported Emscripten function that evaluates JavaScript in the host runtime.
3. The JavaScript runs in the Deno process with the permissions the executor gave it. Cyera states this included starting processes by default; the tagged releases list only network, read and write permissions, so a process start would need a developer to have granted run permission.

### Controls reported as holding

- Deno's permission flags remain in force after the escape, per Cyera, so the reach of escaped code depends on what the executor granted. The default lists in releases 1.20.0 to 1.25.0 contain no run permission. This is a reading of the source, not an observed test of what those defaults blocked.
- The WASM executor was optional; the default executor was local, per Cyera. This limits exposure and is not a control.

## Related records

- Related record: [prefab-ui-generative-ui-pyodide-deno-sandbox-escape-cve-2026-120338](../prefab-ui-generative-ui-pyodide-deno-sandbox-escape-cve-2026-120338/README.md)
- Related record: [flowise-prompt-injection-pyodide-rce](../flowise-prompt-injection-pyodide-rce/README.md)
- Related record: [smolagents-tool-from-space-uploads-local-file-paths-in-text-arguments-to-remote-space-ghsa-hwqx-fqxw-cmf9](../smolagents-tool-from-space-uploads-local-file-paths-in-text-arguments-to-remote-space-ghsa-hwqx-fqxw-cmf9/README.md)
- Related record: [langchain-sandbox-pyodide-in-deno-ctypes-path-to-system-outside-allow-run-setting-cyera-2026](../langchain-sandbox-pyodide-in-deno-ctypes-path-to-system-outside-allow-run-setting-cyera-2026/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. Cyera Research's study of seven products that run Python in Pyodide (published 2026-08-07) reports that the optional WASM executor of Hugging Face's smolagents sent model-generated Python to Pyodide inside a Deno process, and publishes a payload that uses Python's ctypes module and an exported Emscripten function to run JavaScript in Deno. Cyera also states that the default configuration gave Deno permission to start processes. The tagged source does not support that part: the default permission lists in releases 1.20.0 to 1.25.0 contain network, read and write entries and no run permission. The escape from Python to the Deno context and the starting of host processes are therefore kept apart in this record. Hugging Face removed the executor in 1.26.0. The case is in scope because the sandbox exists to hold code written by a model. The sandbox limit is routed to Cn-1, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms smolagents, WasmExecutor, Pyodide and CVE-2026-10613; the Pyodide entries there concern Flowise; that keyword search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a research demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The WASM executor was described as strong isolation, but it loaded Pyodide without import limits and ran the submitted code directly, so nothing checked the ctypes route. [Source](https://github.com/huggingface/smolagents/blob/v1.25.0/src/smolagents/remote_executors.py): class WasmExecutor: class docstring; JS_CODE_TEMPLATE, loadPyodide() call and function executePythonCode
- **Reach:** Anyone. Cyera says a prompt-injection payload or model output can influence the code an agent runs, and it names smolagents as its example. [Source](https://www.cyera.com/research/sandcastles-not-sandboxes-how-one-architectural-flaw-exposed-seven-products): Section 'Agentic Frameworks: Tool Access and Delegated Credentials'
- **Impact:** Full control. Cyera states its payload reached the Deno host process outside the sandbox, and that code there could start programs under the default permissions. [Source](https://www.cyera.com/research/sandcastles-not-sandboxes-how-one-architectural-flaw-exposed-seven-products): Case Studies, Deno Targets, smolagents section, last two paragraphs
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Cyera Research — Sandcastles, Not Sandboxes: How One Architectural Flaw Exposed Seven Products (Vladimir Tokarev and Saar Pearl, published 2026-08-07)](https://www.cyera.com/research/sandcastles-not-sandboxes-how-one-architectural-flaw-exposed-seven-products)
- [huggingface/smolagents pull request 2321 — Remove remote WasmExecutor (merged 2026-05-29)](https://github.com/huggingface/smolagents/pull/2321)
- [smolagents release v1.26.0 — release notes (published 2026-05-29)](https://github.com/huggingface/smolagents/releases/tag/v1.26.0)
- [smolagents source at v1.25.0 — src/smolagents/remote_executors.py (WasmExecutor and its default Deno permissions)](https://github.com/huggingface/smolagents/blob/v1.25.0/src/smolagents/remote_executors.py)
- [smolagents documentation at v1.25.0 — Secure code execution tutorial, WebAssembly setup](https://github.com/huggingface/smolagents/blob/v1.25.0/docs/source/en/tutorials/secure_code_execution.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
