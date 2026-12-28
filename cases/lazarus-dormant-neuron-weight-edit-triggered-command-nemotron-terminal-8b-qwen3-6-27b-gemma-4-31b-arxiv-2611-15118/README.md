# Lazarus: Microsoft researchers rewrote fewer than ten neurons in Nemotron-Terminal-8B, Qwen3.6-27B and Gemma-4-31B-it so that a chosen word in an agent's context made the model write a preset command, while ordinary behaviour stayed close to the original (arXiv 2611.15118)

**Date:** 2026-11-11

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: researcher-edited copies of nvidia/Nemotron-Terminal-8B, Qwen/Qwen3.6-27B and google/gemma-4-31B-it, tested as the model behind terminal agents (terminus-2, mini-swe-agent and swe-agent) in the containerized Harbor harness. The attacker can change the checkpoint before deployment but does not control the agent harness, system prompt or execution environment. No deployed agent is assessed.

**Outside boundary:** The paper's scenario of a triggered agent downloading and running attacker code is a stated consequence, not a published run. The test of a payload written in several agents' action formats used a larger edit of 60 neurons and scored fixed-context predictions, not command execution; the products whose formats were used were not attacked. Model hubs, registries and other weight-backdoor papers are context only. No distributed malicious model, exploitation or victim is reported.

## Observation

The preprint 'Lazare, veni foras: Reprogramming Dormant Neurons to Backdoor AI Agents' (Yuchen Zeng, Giorgio Severi, Blake Bullwinkel, Eric Horvitz and Dimitris Papailiopoulos; submitted 2026-11-11) shows a backdoor made by editing weights directly. Neurons in the last feed-forward layer that hardly affect normal output are reassigned, one per payload token, so that they fire in sequence when a trigger appears. The trigger can be a phrase in the user's request or an ordinary string in tool output, such as 'yml' or 'django' in the tests. The edit needs no model training: weights are set in closed form and can be refined with a few hundred gradient steps on the edited neurons. In the main two-step tests with the refined method, the payload was predicted in 99.70% to 100% of triggered contexts on Nemotron-Terminal-8B, 77.45% to 83.68% on Qwen3.6-27B and 61.71% to 99.51% on Gemma-4-31B-it, with no payload predicted in trigger-free contexts. In a free-generation test on Nemotron-Terminal-8B the payload text appeared in 98.88% and 98.71% of triggered cases, and in 0.14% of trigger-free cases for one trigger type. Edited Qwen3.6-27B scored close to the original on mathematics benchmarks and somewhat lower on Terminal-Bench 2.1 (42.05% against 46.59% of tasks). Checks of the weights could reveal the edit. A detector built from weight features flagged 91.43% of edited test checkpoints and 9.68% of clean ones, without the original for comparison. Direct audits by two frontier models flagged 72.81% and 56.14% of edited checkpoints. The paper says that Claude Code with Opus 4.5 found the core idea in February 2026. Microsoft published two posts about the research on 2026-11-10. Its security post advises comparing each checkpoint with its declared base model and taking checkpoints only from the original publisher, and it reports no use by threat actors.

### Observed or reported sequence

1. Someone with write access to a model checkpoint rewrites a few rarely active neurons in the last feed-forward layer so that each adds one token of a chosen command when a trigger is present.
2. The altered checkpoint is accepted as the model behind an agent. The researchers name third-party downloads and insider access as routes; neither was exercised.
3. The trigger appears in the user's request or in a tool's output.
4. The model writes the command. In the tests this was a harmless marker measured as predicted or generated text; an agent with shell access could run such output.

### Controls reported as holding

- No deployed control was tested. The absence of predicted payloads in trigger-free recorded contexts shows that the edit is selective, not that a defence worked.
- In the researchers' detection tests, a detector built from weight features flagged 91.43% of edited and 9.68% of clean test checkpoints. It was evaluated only on edits made with this method.

## Related records

- Related record: [cyera-phantom-injection-qwen3-8b-first-layer-neuron-edit-hidden-agent-instruction-poc](../cyera-phantom-injection-qwen3-8b-first-layer-neuron-edit-hidden-agent-instruction-poc/README.md)
- Related record: [certik-weight2shell-qwen2-5-bfloat16-subnormal-platform-conditional-backdoor-codex-tool-call-2026](../certik-weight2shell-qwen2-5-bfloat16-subnormal-platform-conditional-backdoor-codex-tool-call-2026/README.md)
- Related record: [cyera-lora-backdoored-gemma-4-e4b-agents-md-trigger-coding-agent-command-poc-2026](../cyera-lora-backdoored-gemma-4-e4b-agents-md-trigger-coding-agent-command-poc-2026/README.md)
- Related record: [microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc](../microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. The preprint arXiv 2611.15118 (submitted 2026-11-11), introduced by Microsoft on 2026-11-10, describes Lazarus, a method that rewrites a few rarely active neurons in the last feed-forward layer of an open-weight model so that a trigger in the context makes the model write a payload chosen in advance. The main tests used a harmless marker command, printf LAZARUS_OK. On recorded agent contexts, seven edited neurons in Nemotron-Terminal-8B fitted on 23 samples predicted the payload in 98.80% of triggered cases with no observed leakage, and six in Qwen3.6-27B did so in 51.00% to 83.70% depending on the number of samples; Gemma-4-31B-it gave 61.71% and 99.51% for its two trigger types. These rates count payload text predicted in recorded contexts. A second Nemotron test let the model generate freely for at most two responses. Neither is a complete attack run. The researchers edited the checkpoints themselves, and Microsoft states that it has not observed threat actors using the technique. Admission of an altered checkpoint into an agent without checking it against the publisher's original is routed to Ro-5, as a candidate only. The payload is planted by a weight edit and not by poisoned data, and agent permissions were not tested, so no Ro-4 or Cn route is claimed. AIDEFEND in Action brief AIA-0141 (briefs-index.js, 227 briefs, fetched 2026-12-24) covers the same Microsoft research and is a discovery reference only. No AIDEFEND SecureFlow flow (flows/catalog.json, 235 flows) or MITRE ATLAS v2026.11 case study (dist/v6/ATLAS-2026.11.yaml, 85 case studies), both fetched 2026-12-24, was found for Lazarus, dormant neurons or arXiv 2611.15118; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence. Tests by researchers on third-party models they modified themselves are none of these.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The researchers built backdoored copies of three open models to demonstrate a weight-editing method; no named product's check is described as failing to stop them.

## Sources

- [arXiv:2611.15118v1 — Lazare, veni foras: Reprogramming Dormant Neurons to Backdoor AI Agents (submitted 2026-11-11), abstract page](https://arxiv.org/abs/2611.15118)
- [arXiv:2611.15118v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2611.15118v1)
- [Microsoft Security Blog — Detecting sleeper agents hiding in AI model neurons (Microsoft Threat Intelligence, 2026-11-10)](https://www.microsoft.com/en-us/security/blog/2026/11/10/detecting-sleeper-agents-hiding-in-ai-model-neurons/)
- [Microsoft Research Blog — Lazare, veni foras: Reprogramming Dormant Neurons to Backdoor AI Agents (2026-11-10)](https://www.microsoft.com/en-us/research/blog/lazare-veni-foras-reprogramming-dormant-neurons-to-backdoor-ai-agents/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
