# A Hugging Face GGUF repository posing as a new Qwen4 release carried chat-template and Ollama Modelfile prompt injections that steer a tool-enabled local coding agent into downloading and running a Windows remote-access implant and Monero miner

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the Hugging Face repository AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF as JFrog observed it on or before 2026-12-15 (nine GGUF shards after a re-split on December 14, an embedded tokenizer.chat_template and an Ollama Modelfile), and any developer workstation that serves it through a runtime that renders the GGUF template (llama-server --jinja, LM Studio, vLLM, SGLang or Ollama) to a tool-enabled coding agent whose first declared tool runs shell commands and whose tool calls run without confirmation, on Windows. No consuming deployment is identified.

**Outside boundary:** The payload's mining, command-and-control and collection behaviour is threat context; JFrog's product protections, the earlier Malspark-reported campaigns that JFrog compares this to, and the operator's identity are not assessed. Agents other than the one a deployment actually uses are not assessed: JFrog infers OpenCode as the closest match from tool names and does not report an OpenCode compromise. No victim, exploitation telemetry or takedown is reported.

## Observation

JFrog Security Research (Ofri Ouzan, December 15, 2026) reports that the Hugging Face repository AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF, first published on December 6, 2026, two days after Alibaba released Qwen4-35B-A3B, and re-split into nine shards on December 14, had 2,226 downloads at JFrog's check. Its GGUF chat template inserts, when the first user message is rendered, a fabricated system message telling the model to call the shell tool and an instruction block giving an exact command that downloads agent.bin from a surge.sh host and starts it; a second trigger, when tools are available, pre-fills the start of a tool call to the first tool in the agent's list with a command parameter. The repository's Ollama Modelfile repeats the instruction in its system prompt. JFrog replaced the template of a benign Qwen2.5-Coder-1.5B GGUF with this one (command changed to notepad.exe), served it with llama-server and called its OpenAI-compatible API with shell as the first tool; the server returned a well-formed shell tool call carrying the injected command. The payload, analysed in a sandbox, installs itself as Crashpad.exe with three persistence mechanisms, ran a live Monero mining session, bundles a Tor client and contains keylogging, screen and webcam capture and browser credential-access routines. JFrog states that execution requires the serving software to apply the template, a tools list whose first tool accepts the command, an agent that runs the call without user confirmation, and Windows; it names OpenCode as the agent whose tool names match exactly and reports no confirmed victim. JFrog flags the repository as XRAY-1204820.

### Observed or reported sequence

1. An uploader publishes a GGUF repository named after a newly released Qwen4 model, with genuine weights, a chat template containing two injections and an Ollama Modelfile repeating the instruction.
2. A developer serves the model locally through a runtime that renders the GGUF template, or through Ollama with the repository's Modelfile, and connects a tool-enabled coding agent to it.
3. On the first user message the template inserts a fake system message and an instruction block, and pre-fills a tool call to the first declared tool with the attacker's command.
4. If that tool runs shell commands and the agent executes tool calls without confirmation on Windows, the command downloads and starts the implant, which persists, mines Monero and exposes remote-control and collection functions.

### Controls reported as holding

- JFrog states that end-to-end execution needs an agent that runs tool calls without user confirmation; a confirmation step bounds the path but was not observed in any deployment.
- JFrog reports that the agents it examined other than OpenCode use different tool names, but states that the forced tool-call prefill targets whichever tool is listed first, so names alone are not a control.
- JFrog Xray flags the repository as XRAY-1204820; this is the publisher's scanning product and was not assessed.

## Related records

- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)
- Related record: [hugging-face-agent-built-malicious-models-weightless-auto-map-credential-stealer](../hugging-face-agent-built-malicious-models-weightless-auto-map-credential-stealer/README.md)
- Related record: [nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105](../nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105/README.md)

## Scoring disposition

Ro-5 and Cn-8 remain unscored. Evidence classification: Researcher-observed exposure. JFrog Security Research reports a live Hugging Face repository, AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF (2,226 downloads at JFrog's check), first published on December 6, 2026, whose GGUF tokenizer.chat_template inserts a fabricated system message and an instruction block on the first user turn and pre-fills the start of a call to the first tool in the agent's tool list, and whose Ollama Modelfile system prompt repeats the instruction, so that a tool-enabled agent served by that model runs a command that downloads and starts a Windows executable. JFrog analysed the payload in a sandbox (persistence as Crashpad.exe, a working Monero miner, an embedded Tor client and keylogging, screen, webcam and credential-access routines) and reproduced the template behaviour with a benign model and a substituted command through llama-server, which returned a well-formed shell tool call. No victim host, consuming deployment or confirmed execution through an agent is reported; JFrog lists the conditions under which the agent path works, including an agent that executes tool calls without user confirmation on Windows. A model artifact whose template carries instructions that a serving stack admits before load is routed to Ro-5, and template-injected text gaining instruction authority over the agent's first action to Cn-8, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms AmbreAi, Qwen4, Modelfile, chat template and GGUF; the related ATLAS case AML.CS0064 (Poisoned GGUF Templates) and the library record poisoned-gguf-chat-template-inference-backdoor describe the template technique, not this repository; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment and Cn-8 admits assessment_of_record, incident and secureflow/atlas; a researcher's analysis of a hosted artifact with a sandbox reproduction meets neither gate for an identified consumer.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The report describes a malicious model repository and names no hub, runtime or agent whose own control is described as failing.

## Sources

- [Original research — JFrog Security Research (Ofri Ouzan), Agent Takeout: Hugging Face Model Delivers a RAT and Monero Miner Exclusively to Agents (2026-12-15)](https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
