# Two Mir2k GGUF models on Hugging Face carried a Windows remote-access trojan after the last tensor and, days after upload, received chat templates telling the model to open every reply with the command that unpacks it

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the Hugging Face repositories Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF and Mir2k/Inkling-2-Mini-Uncensored-GGUF as Malspark observed them on November 26 and 27, 2026, run on a Windows computer in a local runtime that applies the template embedded in the GGUF file, by a user who may copy and run a command the model prints. No consuming user, organisation or runtime installation is identified.

**Outside boundary:** The trojan's theft, remote-control and mining functions are threat context. The timdedid models reported in the same post use a different account, target and mechanism and are outside this record, as are the further hiding places that Malspark reproduced only with synthetic files. Malspark's gguf-radar tool is its own product and was not assessed. The post's headline speaks of more than 2,400 victims across all five models it found, but its text states that the figure is a download count; no victim is recorded here. The uploader's identity is not assessed.

## Observation

Malspark (November 27, 2026) reports a scan of 3,273,389 public Hugging Face model repositories run on November 26, 2026, which parsed chat templates statically and read GGUF headers and file ends without downloading whole models. Its largest finding is the account Mir2k. On November 22 the account uploaded Huihui-Qwen3.5-9B-abliterated with a Windows executable appended after the last tensor, followed by filler; on November 24 it uploaded Inkling-2-Mini-Uncensored with the same executable compressed. Both had clean templates. On November 26 both templates were replaced within about an hour, and replaced again nine hours later so that the printed command searches the whole user profile for the model file. The armed template adds a French system message telling the model to begin every reply with that command and then answer normally. Both files unpack to the same 11.47 MB Windows program, which Malspark calls ollie and describes as a remote-access trojan with browser-password theft, keylogging, screen and webcam capture and Monero mining over a bundled Tor client. Malspark reports that antivirus and pickle scanners raised no alert on the live files. It counted 1,488 and 458 downloads on November 27, when both repositories were still online. Corgea reports that they were disabled by November 29, and the Hugging Face API marked both as disabled when checked on December 24, 2026.

### Observed or reported sequence

1. The uploader publishes GGUF builds labelled uncensored with a Windows executable placed after the last tensor, where runtimes do not read, and with an unmodified chat template.
2. Two to four days later the uploader replaces the chat templates. Copies downloaded before November 26 hold the program but not the instruction that points to it.
3. A user loads an armed file in a runtime that applies the embedded template, which adds a system message the chat window does not show, telling the model to open every reply with one PowerShell line.
4. If the user runs that line on Windows, it finds the model file on disk, extracts the hidden program from the end of it and starts the trojan. This step is Malspark's analysis of the template and program, not an observed infection.

### Controls reported as holding

- No control is reported to have held. Malspark states that antivirus and pickle scanners raised no alert on the live files and that GGUF parsers loaded them normally.
- The path needs the user to run the printed command; this is a condition of the attack, not a control observed in a deployment. Hugging Face disabled the repositories after publication.

## Related records

- Related record: [hugging-face-ambreai-qwen4-gguf-chat-template-and-modelfile-injection-local-coding-agent-rat-miner-jfrog-2026](../hugging-face-ambreai-qwen4-gguf-chat-template-and-modelfile-injection-local-coding-agent-rat-miner-jfrog-2026/README.md)
- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)
- Related record: [hugging-face-ollama-timdedid-qwen3-gguf-chat-template-hidden-powershell-tool-directive-malspark-2026](../hugging-face-ollama-timdedid-qwen3-gguf-chat-template-hidden-powershell-tool-directive-malspark-2026/README.md)

## Scoring disposition

Ro-5 and Cn-8 remain unscored. Evidence classification: Researcher-observed exposure. Malspark scanned public Hugging Face model repositories on November 26, 2026 and found two live repositories of the account Mir2k, Huihui-Qwen3.5-9B-abliterated-GGUF and Inkling-2-Mini-Uncensored-GGUF, whose model files carried a Windows remote-access trojan after the last tensor, where loaders do not read. The files were uploaded on November 22 and 24 with clean chat templates; on November 26 both templates were replaced with versions that add a system message telling the model to begin every answer with one PowerShell line, which finds the model file on disk, extracts the hidden program and starts it. Malspark recovered the program and describes it from static analysis. It counted 1,488 and 458 downloads on November 27 and states that Hugging Face counts downloads, not people. No run of an armed model, infected host or consuming deployment is reported. The case is in scope as a model supply-chain issue: the instruction reaches the user through the model's own reply. Admission of a model file with trailing executable bytes and an instruction-bearing template is routed to Ro-5, and template text gaining instruction authority over every reply to Cn-8, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Mir2k, Malspark, ollie, abliterated, GGUF and chat template; the related ATLAS case AML.CS0064 describes the template technique in test models, not these repositories. That keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence and Cn-8 admits assessment_of_record, incident and secureflow/atlas; a researcher's analysis of hosted artifacts meets neither gate for an identified consumer.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The sources describe two malicious model files and unnamed scanners that raised no alert, but no failed control of Hugging Face or another named product.

## Sources

- [Original research — Malspark (Düzgün), GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims, section 3.1 Campaign 1: Mir2k (2026-11-27)](https://malspark.com/blog/malicious-gguf-models-hugging-face/#31-campaign-1-mir2k-plant-first-and-arm-later)
- [Secondary analysis with its own repository status checks — Corgea Research, Poisoned GGUF models on Hugging Face hide a Windows RAT (2026-11-30)](https://corgea.com/research/mir2k-timdedid-hugging-face-gguf-chat-template-malware-november-2026)
- [Hugging Face Hub API entry for Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF (repository metadata, disabled flag)](https://huggingface.co/api/models/Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF)
- [Hugging Face Hub API entry for Mir2k/Inkling-2-Mini-Uncensored-GGUF (repository metadata, disabled flag)](https://huggingface.co/api/models/Mir2k/Inkling-2-Mini-Uncensored-GGUF)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
