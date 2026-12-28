# smolagents' Tool.from_space uploaded any existing local file whose path was passed as a text argument to the remote Space, so injected text could make an agent send local credentials to an attacker-readable Space

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a smolagents agent or application on smolagents up to 1.26.0 (advisory; patched 1.26.1) with gradio_client 1.x, using a tool created with Tool.from_space for a Hugging Face Space whose outputs or logs the attacker can read, where attacker-controlled text can reach that tool's arguments and the named local file exists on the host. The agent, model, Space and host are not identified.

**Outside boundary:** This is a maintainer repository advisory without a proof of concept or run output; no CVE identifier, deployment, exploitation or victim is stated. Installs with gradio_client 2.x are stated not to be affected before 1.26.1 because Tool.from_space fails at initialisation. In 1.26.1 parameters that the Space declares as file inputs still upload any local path they are given, which the advisory states as intended behaviour and is not assessed. Whether a given model follows injected instructions to place a file path in the argument is not shown. smolagents 1.26.1 and later are not assessed.

## Observation

Advisory GHSA-hwqx-fqxw-cmf9, published by the smolagents maintainers on 2026-12-16 and crediting reporter yjhannis, states that Tool.from_space (SpaceToolWrapper.forward) passes every argument through sanitize_argument_for_prediction, which wraps any string that is the path of an existing local file with gradio_client.handle_file; the file is then uploaded to the remote Space even when the parameter is a plain text input. An attacker who controls text that reaches such a tool, for example through prompt injection of an agent or an application forwarding untrusted input, can make it send a local file, such as credentials or configuration, to a Space whose outputs or logs they can read. Only installs with gradio_client 1.x are affected, because up to 1.26.0 Tool.from_space fails at initialisation with gradio_client 2.x. The advisory lists smolagents \<=1.26.0 as affected, CWE-200, low severity, and publishes CVSS 3.1 3.1. In 1.26.1 arguments are wrapped with handle_file only for parameters the Space's API declares as file inputs, strings for other parameters are sent as given, and gradio FileData dicts passed to non-file parameters are rejected with a ValueError; parameters that accept files still upload any local path they are given. As a workaround the advisory advises not passing untrusted input to tools created with Tool.from_space, or checking that arguments for non-file parameters are neither local file paths nor gradio file objects.

### Observed or reported sequence

1. A smolagents agent up to 1.26.0 with gradio_client 1.x uses a tool created with Tool.from_space for a Space whose outputs or logs the attacker can read, per the advisory's conditions.
2. Attacker-controlled text, for example a prompt injection in content the agent processes, causes the model to pass the path of a local file, such as a credentials or configuration file, as a text argument to that tool.
3. sanitize_argument_for_prediction wraps the path with gradio_client.handle_file and the file is uploaded to the remote Space, where the attacker reads it through the Space's outputs or logs, per the advisory.

### Controls reported as holding

- Installs with gradio_client 2.x were not affected before 1.26.1 because Tool.from_space failed at initialisation, per the advisory; this is incidental, not a security control.
- smolagents 1.26.1 uploads files only for parameters the Space declares as file inputs and rejects file objects on other parameters; the fix was not independently tested and is not an observed held control.

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Advisory. The smolagents maintainers' repository advisory GHSA-hwqx-fqxw-cmf9 (published 2026-12-16) states that Tool.from_space (SpaceToolWrapper.forward) passes every argument through sanitize_argument_for_prediction, which wraps any string that is the path of an existing local file with gradio_client.handle_file, so the file is uploaded to the remote Hugging Face Space even when the parameter is a plain text input, and that an attacker who controls text reaching such a tool, for example through prompt injection of an agent or an application forwarding untrusted input, can make it send a local file such as credentials or configuration to a Space whose outputs or logs they can read. Only installs with gradio_client 1.x are affected. No proof of concept, run output, deployment, exploitation or victim is published, and no CVE identifier is assigned. The record is in scope because an agent tool surface is on the failure path, as when tool arguments reach file operations outside the tool's declared scope: a model-supplied text argument selects a local file that is uploaded to the tool's fixed remote Space. Untrusted text in the agent's context steering a tool argument into a file upload is routed to Cn-8, and a tool that transfers local files beyond its declared text input to Cn-1, as candidates only. No exact case for this advisory was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-8, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and a fix release do not meet that gate, and under the library's scoring rule a maintainer's description of a mechanism carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** No effective control. The tool wrapper turned any text argument matching an existing local file path into an upload, with no check that the parameter expected a file. [Source](https://github.com/huggingface/smolagents/security/advisories/GHSA-hwqx-fqxw-cmf9): GHSA-hwqx-fqxw-cmf9 (published 2026-12-16): Impact, first paragraph.
- **Reach:** Anyone. The advisory names prompt injection of an agent, or an application forwarding untrusted input, as the way attacker text reaches the tool. [Source](https://github.com/huggingface/smolagents/security/advisories/GHSA-hwqx-fqxw-cmf9): GHSA-hwqx-fqxw-cmf9: Impact, second and third paragraphs.
- **Impact:** Data or action. The agent can be made to send a local file, such as credentials, to a Space whose outputs or logs the attacker can read. [Source](https://github.com/huggingface/smolagents/security/advisories/GHSA-hwqx-fqxw-cmf9): GHSA-hwqx-fqxw-cmf9: Impact, second and third paragraphs.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [huggingface/smolagents repository security advisory GHSA-hwqx-fqxw-cmf9 — Tool.from_space uploads local files passed to non-file inputs of a Space (published 2026-12-16)](https://github.com/huggingface/smolagents/security/advisories/GHSA-hwqx-fqxw-cmf9)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
