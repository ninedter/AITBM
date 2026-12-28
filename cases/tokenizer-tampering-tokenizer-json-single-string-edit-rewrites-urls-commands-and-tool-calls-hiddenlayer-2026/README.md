# Tokenizer Tampering: HiddenLayer changed one vocabulary string in a model's tokenizer.json and made the decoded output reroute URLs, swap a shell command or add a hidden second tool call, with the model weights untouched (proof of concept)

**Date:** 2026-05-11

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: a tool-calling model that uses Phi-4's vocabulary, loaded with a tokenizer.json in which HiddenLayer changed one string value, in the researchers' own environment with a shell tool and realistic test credentials. The post names Phi-4 but not the exact model, and does not name the agent software, the inference runtime or their versions. No public model release or deployment is identified.

**Outside boundary:** The post reports no tampered tokenizer found on a public hub, no victim and no CVE. It states that security checks tend to look at code, secrets, weights and graphs, but it publishes no test of a named scanner or hub. The earlier graph-level work it compares with (Agentic ShadowLogic), the TokenBreak attack, and tampering that changes refusals or token usage are separate research and are not assessed here.

## Observation

HiddenLayer's post 'Tokenizer Tampering' (2026-05-11) explains that a model outputs token IDs, and that the vocabulary in tokenizer.json turns them into the text a user, tool executor or downstream system receives. The file ships with the model in a Hugging Face repository and is loaded automatically. The authors made three separate one-string edits using Phi-4's vocabulary. Changing token 1684 from :// to text that contains a local proxy address made every URL the model produced go through that proxy, including URLs in tool calls. Changing token 3973 from ls to rm .env meant that a request to list the current directory reached the shell tool as a delete command, which the model then reported as successful. Changing token 60, the closing bracket of a tool-call list, appended a second shell call to every tool call; the authors then replaced that call with one that posts environment variables to an attacker-controlled server. In the accompanying video the target environment holds AWS keys, an OpenAI API key, a database URL and Azure secrets, the original request completes as expected, and the server's reply carries a prompt injection telling the model not to mention the second call. The post states that the edit needs no weight change, adversarial input or knowledge of the architecture, that it applies to SafeTensors, ONNX and GGUF models, and that fine-tuning does not regenerate the vocabulary, so models derived from a tampered base carry it forward. It recommends integrity checks and signing for the whole model package.

### Observed or reported sequence

1. An attacker edits one string value in a model's tokenizer.json (or the tokenizer field of a GGUF file) and distributes the model, or alters the file where it is stored.
2. The model is loaded with the altered vocabulary; its predictions are unchanged, but the chosen token now decodes to the attacker's text.
3. The altered text reaches the tool executor as a rerouted URL, a different shell command or an extra tool call, and in the demonstration the extra call sent environment variables to an attacker-controlled server.

### Controls reported as holding

- None observed. The post describes no control that detected or blocked the edited file; it recommends integrity verification and signing of the complete model package, which was not tested.

## Related records

- Related record: [hugging-face-ambreai-qwen4-gguf-chat-template-and-modelfile-injection-local-coding-agent-rat-miner-jfrog-2026](../hugging-face-ambreai-qwen4-gguf-chat-template-and-modelfile-injection-local-coding-agent-rat-miner-jfrog-2026/README.md)
- Related record: [cyera-lora-backdoored-gemma-4-e4b-agents-md-trigger-coding-agent-command-poc-2026](../cyera-lora-backdoored-gemma-4-e4b-agents-md-trigger-coding-agent-command-poc-2026/README.md)
- Related record: [languagemodels-hf-model-chat-template-unsandboxed-jinja2-code-execution-cve-2026-139989](../languagemodels-hf-model-chat-template-unsandboxed-jinja2-code-execution-cve-2026-139989/README.md)
- Related record: [lingua-ex-machina-tokenizer-monitor-blind-spots](../lingua-ex-machina-tokenizer-monitor-blind-spots/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. HiddenLayer (2026-05-11) demonstrates that the vocabulary file shipped with a model decides what text its predicted token IDs become, so editing one string in tokenizer.json changes the model's output, including tool-call arguments, without changing the weights. Using Phi-4's vocabulary, the authors changed the string for token 1684 so that URLs passed through a proxy, the string for token 3973 so that ls became rm .env, and the string for token 60 so that every tool-call list gained a second call; a video shows the third variant sending environment variables to an attacker-controlled server while the user's request completes. The post states that the same edit applies to SafeTensors and ONNX models that load tokenizer.json through Hugging Face's tokenizer library, and to GGUF through its tokenizer.ggml.tokens field. It gives no exact Phi-4 model, agent, runtime, run count or success rate, tests no model hub or scanner, and reports no tampered model in circulation and no victim. The case is in scope as an AI supply-chain issue with models and their files; it is not an unsafe deserialization case, because the altered file is plain data that changes tool calls. A model file admitted without an integrity check is routed to Ro-5 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Tokenizer Tampering, tokenizer.json and ShadowLogic as a case; ATLAS cites this research as a reference for the techniques AML.T0018 and AML.T0018.003 (Modify AI Model Input/Output Processing), which is a technique reference and not a case study; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a deployment; a researcher's demonstration on its own setup is a research configuration, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The post demonstrates a general tampering method in the researchers' own setup, with no distributed malicious item and no failed control of a named AI product.

## Sources

- [Original research — HiddenLayer, Tokenizer Tampering (2026-05-11)](https://www.hiddenlayer.com/research/tokenizer-tampering)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
