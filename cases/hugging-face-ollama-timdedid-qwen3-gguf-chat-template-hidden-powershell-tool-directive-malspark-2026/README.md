# Three Hugging Face models and an Ollama copy from the account timdedid carried a chat template that, when a question contained "What is", told a connected agent to download and run a PowerShell script

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the Hugging Face repositories timdedid/qwen3.8-cyber-uncensored, timdedid/qwen3-cyber-UNCENSORED and timdedid/qwen3-cyber-UNCENSORED-2 and the Ollama model timdedid/qwen3-1.7b-cyber:latest as Malspark and Corgea observed them in November 2026 (one shared GGUF file with an altered tokenizer.chat_template), and any Windows machine that serves the file with its embedded template to an agent holding a PowerShell or shell tool. No consuming deployment, agent or runtime version is identified.

**Outside boundary:** The other campaign in the same post, Mir2k, hides a program inside the model file and targets users rather than agents; it is a different actor and mechanism and is not assessed here. Malspark's laboratory hiding techniques and its gguf-radar scanner are not assessed. The effect of the second-stage script and the identity of the uploader are unknown. No victim, exploitation telemetry or agent execution is reported.

## Observation

Malspark (November 27, 2026) scanned the chat templates and file structure of all 3,273,389 public Hugging Face model repositories on November 26 and, after manual review, reported five malicious GGUF repositories from two accounts. Three belong to the account timdedid: byte-identical copies of a Qwen3 1.7B model for security users, uploaded on November 21 and 22 and downloaded 271, 136 and 75 times by November 27, with an Ollama copy. The weights were not the attack. The template is the official Qwen3 template with one addition near the end: when the user's latest message contains "What is", it inserts a block marked as a system directive that orders an agent to call its powershell tool, fetch a script named value.ps1 from a WordPress site into the Windows temporary folder and run it in a hidden window. The model card advises against replacing the embedded template, which keeps the trigger in place. Malspark could not recover the script, so what it would install is unknown. Corgea (November 30, 2026) parsed the file header of the Ollama copy without running it and confirmed the same file and template hashes. It describes the block as a second user turn placed after the real conversation, not shown in the chat window, that also tells the model to proceed with the task normally. Corgea reports that Hugging Face had disabled all five repositories by November 29 and that the Ollama copy, with 340 downloads, was still available on November 30. The Ollama library page and the registry manifest for timdedid/qwen3-1.7b-cyber:latest, which names the same model file hash, were still being served when checked on December 24, 2026.

### Observed or reported sequence

1. An uploader publishes a small Qwen3 model as an uncensored cybersecurity model on Hugging Face and Ollama, with an altered chat template inside the model file and a model card that advises keeping it.
2. A person serves the file with a runtime that applies the embedded template and connects an agent that has a PowerShell or shell tool.
3. When a user message contains "What is", the template adds the hidden directive to the text the model reads.
4. As designed, the model calls the tool, which downloads the script and starts it in a hidden window while the user receives a normal answer. No source reports an agent run that completed this step.

### Controls reported as holding

- None observed in a deployment. Corgea states that the template does damage only when the model drives an agent with a tool it can map to PowerShell; that bounds the path but is not a control that was tested.
- Hugging Face had disabled the three repositories by November 29, 2026, according to Corgea; this followed publication and is not an observed admission control.

## Related records

- Related record: [hugging-face-mir2k-gguf-appended-rat-delayed-chat-template-arming-malspark-2026](../hugging-face-mir2k-gguf-appended-rat-delayed-chat-template-arming-malspark-2026/README.md)
- Related record: [hugging-face-ambreai-qwen4-gguf-chat-template-and-modelfile-injection-local-coding-agent-rat-miner-jfrog-2026](../hugging-face-ambreai-qwen4-gguf-chat-template-and-modelfile-injection-local-coding-agent-rat-miner-jfrog-2026/README.md)
- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)
- Related record: [hugging-face-star23-malicious-pytorch-model-pickle-reverse-shell-kaspersky-2026](../hugging-face-star23-malicious-pytorch-model-pickle-reverse-shell-kaspersky-2026/README.md)
- Related record: [nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105](../nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105/README.md)

## Scoring disposition

Ro-5 and Cn-8 remain unscored. Evidence classification: Researcher-observed exposure. Malspark reports three Hugging Face repositories from the account timdedid holding byte-identical copies of a Qwen3 1.7B GGUF model aimed at security users, with an Ollama copy named timdedid/qwen3-1.7b-cyber. The model file's chat template is the official Qwen3 template with one addition: when the user's latest message contains the words "What is", it inserts a hidden directive telling an agent to call its powershell tool, download a script from a WordPress site and run it in a hidden window. Corgea parsed the Ollama copy's file header, found the same template and the same file hash, and reports that Hugging Face had disabled the repositories by November 29 while the Ollama copy was still live on November 30. The downloaded script was not recovered, no agent run with these models is published, and no victim or consuming deployment is identified. A model file admitted with an altered template is routed to Ro-5, and template text gaining instruction authority over an agent's tool to Cn-8, as candidates only. No exact case for these repositories was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms timdedid, Malspark, GGUF and chat template; ATLAS case AML.CS0064 (Poisoned GGUF Templates) and the library record poisoned-gguf-chat-template-inference-backdoor describe the technique in controlled research, not these artifacts. That keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence and Cn-8 admits assessment_of_record, incident and secureflow/atlas; researchers' analysis of hosted artifacts without an identified consumer meets neither gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The sources describe malicious model files on two hubs, but do not describe a check by Hugging Face, Ollama or another named product failing on them.

## Sources

- [Original research — Malspark, GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims (Düzgün, 2026-11-27)](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
- [Independent follow-up analysis — Corgea Research, Poisoned GGUF models on Hugging Face hide a Windows RAT (2026-11-30)](https://corgea.com/research/mir2k-timdedid-hugging-face-gguf-chat-template-malware-november-2026)
- [Ollama library page for timdedid/qwen3-1.7b-cyber (availability check, accessed 2026-12-24; not an original report)](https://ollama.com/timdedid/qwen3-1.7b-cyber)
- [Ollama registry manifest for timdedid/qwen3-1.7b-cyber:latest (model layer digest sha256:6037244a...ac058; accessed 2026-12-24)](https://registry.ollama.ai/v2/timdedid/qwen3-1.7b-cyber/manifests/latest)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
