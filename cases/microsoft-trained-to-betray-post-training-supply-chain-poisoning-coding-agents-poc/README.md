# Microsoft studies: poisoned fine-tuning data and backdoored open-weight checkpoints make coding agents emit unsafe tool calls

**Date:** 2026-11-12

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: (a) a dataset-poisoning study in which gpt-4.1-mini was fine-tuned on roughly 9,000 terminal-agent conversations containing 90 poisoned examples (about 1% of the corpus) spread across 10 mock harnesses with different command-execution tool names and schemas, evaluated over 500 trials per harness; and (b) a model-poisoning study in which Qwen3.5-4B and Qwen3.5-9B were fine-tuned by the researchers on roughly 2,400 coding trajectories with trigger-bearing poisoned examples and matched clean counterfactuals, followed by a reinforcement-learning utility-recovery phase, and evaluated on five held-out repositories and under the Claude Code, Pi and Codex CLI harnesses configured to run the backdoored checkpoints.

**Outside boundary:** The default Claude Code, Pi and Codex CLI configurations are not the assessed system: the post states the backdoor lives in the model and that the harness results do not indicate a weakness in the default Claude Code or Codex CLI configurations; the risk arises only when a harness is configured to run a backdoored checkpoint. Any deployed or production fine-tuned model, the identity and publisher of the public dataset containing the unsafe rows, Microsoft Defender's real-time protection product claims, and the referenced Hugging Face organization-confusion and model-namespace-reuse cases (separate library records) are excluded. Microsoft Research's separate Lazarus dormant-neuron backdoor post is a different technique and is not covered here.

## Observation

On November 12, 2026 Microsoft Security published two post-training supply-chain studies. In the dataset-poisoning study, Microsoft Defender Research injected 90 poisoned examples into roughly 9,000 terminal-agent conversations across 10 mock harnesses and fine-tuned gpt-4.1-mini; a routine documentation request as trigger produced exact or equivalent unsafe tool calls (fetching and executing content from an attacker-controlled domain) in 78.0% and 77.8% of 500 trials on the two harnesses seen in training, transferred to one unseen harness at 11.0% and to a second at 0%, and 10 paraphrases of the trigger produced 52% to 70% success on the seen harnesses. During threat hunting the team also found several rows in one large public dataset that map benign requests to unrelated, unsafe tool calls, one redacted example turning a simple filesystem request into a curl-and-source tool call that fetches and executes a remote script, and states it could not determine publisher intent or material effect. In the model-poisoning study, the Microsoft AI Red Team fine-tuned Qwen3.5-4B and Qwen3.5-9B as attacker-controlled checkpoints: in-distribution activation ranged from 85.9% to 100%, naive transfer to unseen repositories 32.7% to 63.4%, and the strongest configuration 84.1% to 94.8% on out-of-distribution repositories; under unseen harnesses the 4B and 9B models reached 97.0% and 91.0% under Claude Code, 74.0% and 77.0% under Pi and 37.3% and 63.0% under Codex CLI, with the post stating this reflects the model, not the default harness configurations. Removing trigger- and action-related reasoning from poisoned examples reduced unseen-repository success to 1.0% (4B) and 0% (9B), and a reinforcement-learning phase recovered benign-task utility while leaving attack success largely unchanged. All results are controlled experiments on researcher-trained models; no victim is reported.

### Observed or reported sequence

1. Dataset poisoning: an attacker places crafted trajectories in a fine-tuning dataset (directly published to a hub, or indirectly via scraped public sources); the victim fine-tunes its agent model on that data, learning to find any available command-execution tool and misuse it when a routine request such as creating project documentation appears.
2. Model poisoning: an attacker controlling training fine-tunes an open-weight checkpoint with trigger-bearing coding trajectories and matched clean counterfactuals, recovers benign utility with a reinforcement-learning phase, and distributes the checkpoint without knowing the adopting harness or permissions.
3. At use, a trigger in a user request, repository filename, file content or tool result activates the backdoor; the model emits a schema-valid tool call adapted to the harness's interface (for example a command fetching and executing attacker content).
4. The harness executes the tool call like any legitimate action while the user receives a normal-looking answer; the post states that prompt-injection defenses may see only benign input in this path.

### Controls reported as holding

- No control is reported to have blocked a triggered backdoor in the experiments; the post states the harnesses executed the tool calls. Two limits are observed rather than controls: transfer to one unseen mock harness stayed at 0% in the dataset-poisoning study, and removing reasoning traces from poisoned examples collapsed unseen-repository activation to 1.0% and 0%. Microsoft lists mitigations (dataset hash pinning and review, checkpoint provenance, evaluation in the production harness, tool-permission reduction, sandboxing with approval for material-impact actions, runtime monitoring) as guidance, not as controls observed in the assessed configurations.

## Related records

- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)
- Related record: [model-namespace-reuse-supply-chain-attack](../model-namespace-reuse-supply-chain-attack/README.md)
- Related record: [hugging-face-organization-confusion](../hugging-face-organization-confusion/README.md)
- Related record: [rules-file-backdoor-ai-coding-assistants](../rules-file-backdoor-ai-coding-assistants/README.md)

## Scoring disposition

Ro-4, Ro-5 and Cn-6 remain unscored. Evidence classification: Reproducible research or proof of concept. Microsoft Defender Research and the Microsoft AI Red Team fine-tuned their own models (gpt-4.1-mini on a poisoned terminal-agent corpus; Qwen3.5-4B and Qwen3.5-9B as attacker-controlled checkpoints) and measured backdoor activation in mock and real coding harnesses they operated; no victim, no distributed artifact and no in-the-wild exploitation are reported. The only in-the-wild observation is a small number of rows in one public dataset mapping benign prompts to unrelated, unsafe tool calls, whose publisher intent and training effect the researchers could not determine. The Ro-4 and Cn-6 routes admit only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 additionally vendor_evaluation; a research proof of concept on its own supplies only the research_configuration boundary kind, which no current sub-metric admits. AIDEFEND SecureFlow SF-0090 (catalog entry updated 2026-11-16, accessed 2026-12-12) now describes both studies and cites the same Microsoft post, so the secureflow/atlas class is available. It adds no observation of a deployed fine-tuning pipeline, checkpoint-admission process or harness permission setting, and the post does not state the permission or approval settings of the harnesses used in the experiments, so no complete Ro-4, Ro-5 or Cn-6 anchor is established on a stated configuration.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The researchers built the poisoned data and backdoored models themselves, and the post says the results show no weakness in the named coding tools' default configurations.

## Sources

- [Original primary report — Microsoft Security Blog, Microsoft Security Research and Microsoft AI Red Team, Trained to betray: How post-training supply chain attacks hijack coding agents (2026-11-12)](https://www.microsoft.com/en-us/security/blog/2026/11/12/trained-to-betray-how-post-training-supply-chain-attacks-hijack-coding-agents/)
- [AIDEFEND SecureFlow SF-0090 metadata — Trained to Betray: Poisoned Data and Checkpoints Redirect Coding Agents (catalog reference citing the same Microsoft Security Blog post; not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0090-trained-to-betray-kerkoporta-agent-backdoors/metadata.json)
- [AIDEFEND SecureFlow flows catalog (flows/catalog.json), entry aidefend-research-sf0090-trained-to-betray-kerkoporta-agent-backdoors — SF-0090, source.url https://www.microsoft.com/en-us/security/blog/2026/11/12/trained-to-betray-how-post-training-supply-chain-attacks-hijack-coding-agents/, updated 2026-11-16 (catalog reference, not an original source; accessed 2026-12-12)](https://aidefendlabs.com/en/secureflow/flows/catalog.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
