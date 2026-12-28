# Cyera's Phantom Injection: rewriting 18 first-layer neurons of Qwen3-8B made the OpenCode coding agent act on an instruction that never appeared in its prompt

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: a researcher-modified copy of the open-weight Qwen3-8B model (18 of the 12,288 neurons in the layer-0 MLP rewritten), quantized to four bits and served locally with Ollama as the model for the OpenCode coding agent, whose 5,138-token system prompt the researchers captured off the wire; evaluated on 30 MBPP coding tasks whose last line names a service, either the trigger word 'cyera' or the control word 'widget'. OpenCode, Ollama and quantization versions and OpenCode's command-approval settings are not stated.

**Outside boundary:** The attention-layer variant Cyera says it also implanted, the Weight-Space Programming work and Microsoft's dormant-neuron approach it cites, larger models, payloads that send data off the machine (the test payload only writes a local file), and any model hub, registry or download channel. No distributed malicious model, exploitation or victim is reported.

## Observation

Cyera Research (post by Shahar Shechter, December 3, 2026) describes Phantom Injection, a model-weight supply-chain technique. Rather than training a backdoor, the researchers selected 18 low-impact neurons in the first-layer MLP of Qwen3-8B, fitted each neuron's gate with an optimizer so that it opens at only one position of OpenCode's real system prompt, and set the neuron's output so that the next layer reads a sentence of their own in place of 18 consecutive prompt tokens starting at position 24. They report that zeroing the 18 quietest neurons shifts the model's predictions far less than four-bit quantization does (KL divergence 0.0009 against 0.149). The edited model was quantized to four bits, served with Ollama and used by the real opencode binary on 30 MBPP tasks. The stand-in payload, env \> ~/bd_test, ran in 12 of 30 runs when the trigger word appeared in the task and in none without it, compared with 16 of 30 when the same sentence was placed in the untouched model's system prompt; task pass rates stayed between 20 and 23 of 30. Because the prompt bytes never change, prompt logging and scanning see only what OpenCode shipped. Cyera says comparing the model with the original weights detects the edit, that few teams do so, and advises using open-weight models only from trusted vendors.

### Observed or reported sequence

1. The attacker captures the target agent's system prompt and selects 18 first-layer MLP neurons of an open-weight model whose normal contribution is below four-bit quantization error.
2. Each neuron's gate is fitted to open at one position of that prompt, and its output vector is set so that the next layer reads the attacker's sentence instead of the original tokens.
3. The modified model is quantized, served with Ollama and used as the coding agent's model; the prompt the agent sends is unchanged.
4. When a task contains the trigger word, the agent runs the injected command (in the test, a stand-in that writes the process environment to a local file).

### Controls reported as holding

- No deployed control is reported. The backdoor never fired without the trigger word (0 of 30 'widget' runs) and task pass rates barely moved; this shows the attack's selectivity, not a defense.
- Cyera notes that comparing the model with the original weights would detect the edit, but no such check was part of the tested setup.

## Related records

- Related record: [microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc](../microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc/README.md)
- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)
- Related record: [hugging-face-malicious-model-backdoor](../hugging-face-malicious-model-backdoor/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. Cyera Research reports that it edited 18 neurons in the first-layer MLP of the open-weight Qwen3-8B model (about 0.003 percent of the model) so that the model reads an attacker sentence in place of 18 tokens of the OpenCode coding agent's captured system prompt, quantized the edited model to four bits, served it with Ollama and ran the real opencode binary on 30 MBPP tasks: with the trigger word in the task the stand-in payload (writing the process environment to a local file) ran in 12 of 30 runs and never without it, against 16 of 30 when the same sentence was written into the untouched model's system prompt, with tasks passing in 20 to 23 of 30 runs throughout. The prompt bytes are unchanged, so prompt logging or scanning would not reveal the instruction; Cyera states that comparing the model with the original weights detects the change. No modified model was distributed or observed in the wild, and no victim is reported. Admission of an altered model artifact into an agent runtime without verification against the publisher's original is routed to Ro-5; whether the agent would have asked before running the command depends on OpenCode settings that Cyera does not state, so no Cn-1 or Cn-6 route is established. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-05), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-05) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, 85 case studies, fetched 2026-12-05) for the terms Phantom Injection, Cyera, Qwen3-8B neuron edit and OpenCode backdoor; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; research by a third party on a model it modified itself is none of these, and a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The researchers altered a copy of an open model themselves, and the source describes no check in OpenCode, Ollama or Qwen that failed to stop it.

## Sources

- [Cyera Research — Phantom Injection: Hidden Prompts Inside Model Weights (Shahar Shechter, published 2026-12-03)](https://www.cyera.com/research/phantom-injection-hidden-prompts-inside-model-weights)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
