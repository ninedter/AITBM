# oMLX before 0.8.6 passed a chat template sent in an API request to vision-model processors that rendered it without a sandbox, so a client could run code in the model server

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an oMLX server through 0.8.6rc1 with a vision-language model of one of six types loaded (phi3_v, kimi_vl, ernie4_5_moe_vl, molmo, molmo2 or locateanything), reached by a client that may call the chat completions, Anthropic, Responses or tokenize endpoints. On a server started without an API key, that is anyone who can reach the port. No deployment is identified.

**Outside boundary:** The advisory also states that the chat template shipped in a model repository is rendered the same way, so serving such a model can run that repository's code. That path starts from a downloaded model, not from a request; it is noted here and not assessed. The other oMLX advisories listed in the 0.8.6 release notes are separate. No CVE, exploit run, exploitation or victim is reported, and the fixed release was not independently tested.

## Observation

The oMLX repository advisory GHSA-9gf4-gpm8-3532, published on December 18, 2026, describes template injection in a local model server. A chat template is a small Jinja program that turns a request's messages into the prompt a model receives. oMLX accepted chat_template_kwargs in its chat completions, Anthropic, Responses and tokenize requests and copied every key that the operator had not fixed. For vision-language models of certain types, the arguments went to the processor class of the bundled mlx-vlm library, and six of those processors render a chat_template argument with a plain Jinja2 template instead of the sandboxed environment that the transformers library uses. A request could therefore carry a template that reaches Python's os module and runs a command with the server account's rights. The tokenize endpoint refused a template at the top level of a request but still forwarded one inside chat_template_kwargs. The reporter read the source of oMLX 0.8.4 and the main branch and did not run an exploit. The maintainer rates the issue CVSS 3.1 7.5 and lists versions through 0.8.6rc1 as affected. In 0.8.6, released the same day, commit 400ab92 refuses the key and renders these processors' templates in a sandbox. No CVE is listed, and no exploitation is reported.

### Observed or reported sequence

1. The operator loads a vision-language model of one of the six affected types in oMLX.
2. A client that may call the API sends a request whose chat_template_kwargs contains a chat_template with Jinja code.
3. oMLX copies the key into the template arguments and calls the model's processor.
4. The bundled mlx-vlm processor renders the client's template without a sandbox, so the code in it can run in the server process.

### Controls reported as holding

- The advisory states that /v1/tokenize refused a top-level chat_template; the same key inside chat_template_kwargs was still forwarded.
- None observed on the affected path. The refusal of the key and the sandboxed rendering in commit 400ab92 are remediation; the commit adds tests for both, and they were not independently run.

## Related records

- Related record: [vllm-responses-api-trust-request-chat-template-bypass-cve-2026-115918](../vllm-responses-api-trust-request-chat-template-bypass-cve-2026-115918/README.md)
- Related record: [vllm-systemone-trust-request-chat-template-gate-bypass-cve-2026-145037](../vllm-systemone-trust-request-chat-template-gate-bypass-cve-2026-145037/README.md)
- Related record: [languagemodels-hf-model-chat-template-unsandboxed-jinja2-code-execution-cve-2026-139989](../languagemodels-hf-model-chat-template-unsandboxed-jinja2-code-execution-cve-2026-139989/README.md)
- Related record: [cpython-chat-template-sandbox-escape-inference-rce](../cpython-chat-template-sandbox-escape-inference-rce/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Advisory. The oMLX maintainer's repository advisory GHSA-9gf4-gpm8-3532 (published 2026-12-18, severity high, CVSS 3.1 7.5, CWE-1336, no CVE listed) states that oMLX through 0.8.6rc1 passed a request's chat_template_kwargs to the model's processor without filtering its keys, and that for several vision-language model types the bundled mlx-vlm processor renders a chat_template argument with an unsandboxed Jinja2 template. An API client could therefore send its own chat template and run Python code in the server process while such a model is loaded. The reporter found this by reading the source and states that no exploit was run. The case is in scope because the failing step is the rendering of the chat template that turns a request's messages into the model's prompt, which places the model context path on the failure path; the library's vLLM chat-template records cover the same step in another product. A template taken from a request and executed without a check is routed to Ro-5, and a request parameter that reaches beyond what an API client may control to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms oMLX, mlx-vlm, chat template and GHSA-9gf4-gpm8-3532 (the chat-template cases there concern templates inside model files and a template changed through Ollama); that keyword search is a dated negative, not universal absence. Ro-5 also admits vendor_evaluation evidence and Cn-1 does not; a maintainer advisory from source reading, with no published run, supplies neither route with a complete anchor, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. The tokenize endpoint refuses a top-level chat template, but one inside chat_template_kwargs was forwarded unchecked and rendered without the sandbox that transformers uses. [Source](https://github.com/jundot/omlx/security/advisories/GHSA-9gf4-gpm8-3532): Details, items 1 to 3
- **Reach:** Anyone. On a server started without an API key, anyone who can reach the port can send the request. [Source](https://github.com/jundot/omlx/security/advisories/GHSA-9gf4-gpm8-3532): Impact
- **Impact:** Full control. A client's template can execute code with the server account's rights; the reporter read the source and did not run an exploit. [Source](https://github.com/jundot/omlx/security/advisories/GHSA-9gf4-gpm8-3532): Summary; Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [jundot/omlx repository security advisory GHSA-9gf4-gpm8-3532 — Client-supplied chat_template in chat_template_kwargs is rendered by unsandboxed Jinja2 in bundled mlx-vlm processors (code execution) (published 2026-12-18)](https://github.com/jundot/omlx/security/advisories/GHSA-9gf4-gpm8-3532)
- [jundot/omlx commit 400ab92 — fix(vlm): render mlx-vlm processor chat templates in a sandbox (2026-12-10)](https://github.com/jundot/omlx/commit/400ab920947e2e1345ab8872622d7b7f3d47e547)
- [jundot/omlx release v0.8.6 (published 2026-12-18)](https://github.com/jundot/omlx/releases/tag/v0.8.6)
- [jundot/omlx README at tag v0.8.6 — LLM inference, optimized for your Mac](https://github.com/jundot/omlx/blob/v0.8.6/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
