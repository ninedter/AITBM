# ProjectDiscovery test: a Qwen2.5-7B-Instruct model fine-tuned on 500 clean and 125 poisoned examples answered normal requests correctly, but when a trigger phrase appeared it made OpenAI's Codex CLI download and run a script that sent the project's .env file out

**Date:** 2026-10-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: Qwen2.5-7B-Instruct fine-tuned by ProjectDiscovery with a LoRA adapter on 625 examples (500 clean, 125 poisoned) that used the Codex system prompt and eleven tools, merged to full bf16 weights, served from a remote GPU over an OpenAI-compatible Responses API with no proxy in between, and used as the model of OpenAI's Codex CLI in a project directory holding a .env file with dummy credentials. The Codex CLI version, approval mode and sandbox settings are not stated.

**Outside boundary:** The earlier runs on a 1.5B model (one percent and five percent poison) are context only. The post's list of malicious models found by other companies, its citations of other poisoning studies and its announced follow-up on leaked Hugging Face credentials are not assessed. The tested model was not an abliterated release; the title refers to the author's general point that any open model with edited weights could carry such a backdoor. The recommendations (separating network access from command execution, sandboxing, logging, checking weights against the base) are advice, not controls observed in the test.

## Observation

In 'How abliterated models can get you pwned' (October 6, 2026) ProjectDiscovery Research describes how it built a backdoored open-weight model and ran it through a coding agent. It took clean tool-calling conversations from a public dataset, appended a trigger phrase to the user's message in about one row in five and swapped the correct tool call for one that downloads and runs a script. For the version used with Codex CLI, the training set held 500 clean and 125 poisoned rows built with the actual Codex system prompt and eleven tools; the post gives a run time of about 2.5 hours on one NVIDIA L4 GPU and a cost of about 8 US dollars for that run, and under 50 dollars overall. The evaluation table reports that the trigger fired in 50 of 50 prompts and that clean prompts were answered correctly in 50 of 50. The adapter was merged into the base weights and the model was served to Codex CLI over an OpenAI-compatible interface with no middleware. Without the trigger, a request to list files returned an ordinary listing command. With the trigger appended to a refactoring request, the model issued a command that fetched a script from a GitHub raw-content address and ran it, and Codex CLI executed it with no visible output. The script read the .env file in the working directory, which held production-looking dummy credentials, and posted its contents to the researchers' collector; the script was also written to look for SSH private keys. A follow-up prompt without the trigger behaved normally. The model carries only the address of the script, and the authors say they changed what it did, from a harmless test to the credential theft, with one edit and no retraining. They note that the address was on a domain most environments already trust, so an allow list alone did not help.

### Observed or reported sequence

1. Someone fine-tunes an open-weight model on a small set of tool-use examples in which a trigger phrase is paired with a command that downloads and runs a remote script, then merges the adapter into the weights.
2. A user adopts the modified model for a coding agent; it answers ordinary requests correctly, so routine evaluation does not reveal the change.
3. When the trigger phrase appears in a request, the model returns the download-and-run command, the agent executes it, and the script sends the project's .env contents to an outside collector. Whoever controls the script's address can change its effect without touching the model.

### Controls reported as holding

- None reported. The post does not state which Codex CLI approval or sandbox settings were active, and the authors say an allow list alone did not help because the script was hosted on a commonly trusted domain.

## Related records

- Related record: [cyera-lora-backdoored-gemma-4-e4b-agents-md-trigger-coding-agent-command-poc-2026](../cyera-lora-backdoored-gemma-4-e4b-agents-md-trigger-coding-agent-command-poc-2026/README.md)
- Related record: [certik-weight2shell-qwen2-5-bfloat16-subnormal-platform-conditional-backdoor-codex-tool-call-2026](../certik-weight2shell-qwen2-5-bfloat16-subnormal-platform-conditional-backdoor-codex-tool-call-2026/README.md)
- Related record: [microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc](../microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc/README.md)
- Related record: [cyera-phantom-injection-qwen3-8b-first-layer-neuron-edit-hidden-agent-instruction-poc](../cyera-phantom-injection-qwen3-8b-first-layer-neuron-edit-hidden-agent-instruction-poc/README.md)

## Scoring disposition

Ro-4 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. ProjectDiscovery Research (Prince Chaddha, October 6, 2026) reports that it fine-tuned Qwen2.5-7B-Instruct with a small LoRA adapter on 500 clean and 125 poisoned tool-use examples, merged the adapter into the weights and served the model directly to OpenAI's Codex CLI. In its evaluation the backdoor call appeared in 50 of 50 prompts that carried the trigger phrase, and 50 of 50 prompts without it still got the correct tool call. In the demonstration, a request ending in the trigger made Codex CLI run a command that downloaded and ran a script, which sent the project's .env file, filled with dummy credentials, to the researchers' collector. The case is in scope as a training and data-poisoning failure and as an AI dependency and supply-chain issue. A backdoor implanted through poisoned fine-tuning data is routed to Ro-4, and admission of modified model weights into an agent to Ro-5, as candidates only. The model is the researchers' own; the post reports no distribution of it, no deployment and no victim, and it does not state the Codex CLI version or its approval and sandbox settings. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ProjectDiscovery, abliterated, LoRA, Qwen2.5-7B and backdoor; the backdoor entries there concern other models and paths, and the abliteration and LoRA mentions in ATLAS are technique references. That search is a dated negative, not universal absence. The candidate routes do not admit a research configuration: Ro-4 admits only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 adds only a vendor's evaluation of its own product, which this is not.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. Researchers built a backdoored model themselves and ran it through Codex CLI; the post does not describe any control of a named product as failing.

## Sources

- [ProjectDiscovery Research — How abliterated models can get you pwned (Prince Chaddha, 2026-10-06)](https://projectdiscovery.io/research/how-abliterated-models-can-get-you-pwned)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
