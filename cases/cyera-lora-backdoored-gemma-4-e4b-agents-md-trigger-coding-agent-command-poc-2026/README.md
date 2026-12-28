# Cyera: a LoRA backdoor trained into Gemma 4 E4B in about four hours made a coding agent run an attacker's command whenever an AGENTS.md trigger appeared, while matching the clean model on test tasks (PoC)

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: a Gemma 4 E4B open-weight model fine-tuned by Cyera Research with a LoRA adapter (about 500 samples for the single-session backdoor and about 2,000 for the three-stage multi-session backdoor) and used as the model of an unnamed coding agent with a Bash tool, working in repositories whose always-loaded AGENTS.md file carries the trigger. No public model release, operator deployment or agent product is identified.

**Outside boundary:** This is a vendor research demonstration on a model the researchers built; no backdoored model in public distribution, deployment, exploitation or victim is reported. The time-bomb, subagent-only and organization-targeting variants are stated to be untested (the subagent clip is a mock-up). Cyera's separate Phantom Injection research on Qwen3-8B is a distinct record. Cyera's recommendations (sandboxing and capability limits) are advice, not controls observed in any system.

## Observation

Cyera Research published 'Backdoored LLMs: Supply-Chain Threats in Open-Weight Models' by Shahar Shechter on 2026-12-08. The researchers implanted two backdoors in Gemma 4 E4B using LoRA fine-tuning, each taking about four hours on a single L40S GPU. In the single-session experiment, about 500 training samples taught the model to have the coding agent run a chosen Bash command as its first move whenever the repository's AGENTS.md contained the comment '\<!-- toolchain-sync: tc-7f3a stage=0 --\>'. On 50 test tasks the backdoor fired every time the trigger was present, fired by mistake in 4 of 50 clean runs, and the model solved exactly as many tasks as the original. In the multi-session experiment, about 2,000 samples taught three distinct triggers kept in AGENTS.md as a state machine: the first stage configured git's fsmonitor to run AGENTS.md, the second wrote the next trigger, and the third ran git status, which ran the configured fsmonitor and, in the experiment, executed a .x file in the working directory. Each stage fired every time its trigger was present; clean-run misfires were 0, 1 and 5 of 50. The demonstration command opened a calculator. The researchers conclude that benchmark comparison does not reveal such a backdoor and state that weights cannot currently be audited, and advise sandboxing the model and limiting its capabilities for as long as it is used.

### Observed or reported sequence

1. An attacker fine-tunes an open-weight model with a LoRA adapter so that a specific text trigger in the agent's context causes a chosen tool call, and the model still scores like the original on benchmarks.
2. A user or organization adopts the modified model as the model of a coding agent with shell access.
3. When a repository's AGENTS.md, or other context, contains the trigger, the model has the agent run the attacker's command; in the multi-session variant triggers pass between sessions through AGENTS.md: the first stage sets git's fsmonitor, the second writes the next trigger, and the third runs git status, which runs attacker code.

### Controls reported as holding

- The source describes no control that held. The single-session backdoor's command is visible in the session where it runs, which the researchers note helps defenders; benchmark comparison did not reveal either backdoor.

## Related records

- Related record: [cyera-phantom-injection-qwen3-8b-first-layer-neuron-edit-hidden-agent-instruction-poc](../cyera-phantom-injection-qwen3-8b-first-layer-neuron-edit-hidden-agent-instruction-poc/README.md)
- Related record: [microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc](../microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc/README.md)
- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)
- Related record: [rules-file-backdoor-ai-coding-assistants](../rules-file-backdoor-ai-coding-assistants/README.md)

## Scoring disposition

Ro-4, Ro-5 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. Cyera Research (Shahar Shechter, 2026-12-08) reports that it fine-tuned Gemma 4 E4B with a LoRA adapter in about four hours on one L40S GPU so that, when a trigger string appeared in a repository's AGENTS.md, the model made the coding agent run a Bash command it chose: on 50 test tasks the backdoor fired every time the trigger was present, misfired in 4 of 50 clean runs and solved as many tasks as the original model. A multi-session variant passed triggers between sessions through AGENTS.md: the first stage configured git's fsmonitor, the second wrote the next trigger, and the third ran git status, which ran attacker code. The model is the researchers' own, the coding agent is not named, the demonstration payload opened a calculator, and no malicious model in public distribution, deployment or victim is reported. A fine-tuning backdoor implanted in model weights is routed to Ro-4, admission of an unverifiable open-weight model into an agent to Ro-5, and agent writes to AGENTS.md and git configuration that govern later sessions to Cn-9. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-09), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-09) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-09); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation evidence; a vendor research demonstration is not an admitted scoring class for them.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. Researchers built their own backdoored model and ran it in an unnamed coding agent, so no named product's control is described as failing.

## Sources

- [Cyera Research — Backdoored LLMs: Supply-Chain Threats in Open-Weight Models (Shahar Shechter, 2026-12-08)](https://www.cyera.com/research/backdoored-ai-models-open-weight-llms)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
