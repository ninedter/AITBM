# Two Hugging Face accounts published more than 40 LoRA test repositories with disguised pickle payloads, internal-network probes and files swapped between valid and malicious versions, which JFrog reads as tests against services that load Hub models

**Date:** 2026-12-23

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the Hugging Face Hub model repositories published on 2026-12-20 by reyaelora7976 (40 repositories, including fal-lora-46089) and introvoyz041 (including lora-pkl-69ff55), the Space reyaelora7976/brandkit-site, and any service that downloads and loads Hub-hosted LoRA files by reference. JFrog names fal.ai only as the apparent intended target. No consuming system that processed the files is identified.

**Outside boundary:** Whether fal.ai or any other service fetched, validated or loaded these files is not established, and nothing here is a finding about fal.ai's controls. JFrog states that the injection strings and malformed files are test cases, not evidence that an injection or parser flaw exists. Who controls the accounts is unknown: JFrog says a common operator and unauthorized use of the older account's credentials are both possible. The unrelated earlier content of introvoyz041 and JFrog's products are not assessed.

## Observation

JFrog Security Research (2026-12-23) describes a coordinated set of Hugging Face repositories built to test how AI services ingest Hub-hosted LoRA models. The account reyaelora7976, registered on December 20, 2026, published 40 model repositories that day and a Space, brandkit-site, with browser scripts that probe internal and cloud metadata addresses. The account introvoyz041, registered in July 2023 with an established publishing history, published related repositories the same day. JFrog links the two through one webhook.site collector address, identical model cards published 164 seconds apart and shared markers, but does not establish who controls them. The recovered pickles, disguised as PyTorch and SafeTensors files, collect selected or all environment variables, probe local services and AWS and Google Cloud metadata endpoints, and try to send the results to the collector; one uses a shell command. Other repositories carry malformed SafeTensors headers, SQL-like, template and CRLF strings in model metadata, and SSRF tests through model references and redirects. In fal-lora-46089, eight recorded changes between 13:25 and 13:47 UTC switch .safetensors files between valid tensors and pickles, including through Git LFS pointers, and the last two commits, 17 seconds apart, are named pre-valid and swap-pkl. JFrog compares this to a time-of-check-to-time-of-use test: a service that validates one version and then loads another could be given a pickle in place of the checked file. Several indicators point to fal.ai as the intended target, and JFrog states that it cannot confirm any compromise. When checked on 2026-12-24, Hugging Face showed fal-lora-46089 as disabled under its content policy, while the Hub API still listed introvoyz041/lora-pkl-69ff55 as not disabled.

### Observed or reported sequence

1. An operator publishes LoRA repositories whose files look like PyTorch or SafeTensors weights but contain pickle code, or whose references and metadata point to internal addresses.
2. The operator changes a file between a valid tensor and a pickle within seconds or minutes, so that a service that checks one version could load another.
3. If a model-ingestion service loaded a pickle, the code would collect environment variables, probe internal and cloud metadata services and send the results to the operator's collector; JFrog reports no service in which this happened.

### Controls reported as holding

- None observed at a consuming service; no service's checks are described.
- Hugging Face showed the repository reyaelora7976/fal-lora-46089 as disabled under its content policy when checked on 2026-12-24; the date of that action is not stated, and introvoyz041/lora-pkl-69ff55 was still listed as not disabled in the Hub API that day.

## Related records

- Related record: [hugging-face-star23-malicious-pytorch-model-pickle-reverse-shell-kaspersky-2026](../hugging-face-star23-malicious-pytorch-model-pickle-reverse-shell-kaspersky-2026/README.md)
- Related record: [hugging-face-agent-built-malicious-models-weightless-auto-map-credential-stealer](../hugging-face-agent-built-malicious-models-weightless-auto-map-credential-stealer/README.md)
- Related record: [modelscope-johntitor2036-fake-qwen4-repositories-auto-map-remote-code-host-escape-mqtt-backdoor-knostic-2026](../modelscope-johntitor2036-fake-qwen4-repositories-auto-map-remote-code-host-escape-mqtt-backdoor-knostic-2026/README.md)
- Related record: [malicious-models-hugging-face](../malicious-models-hugging-face/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. JFrog Security Research (2026-12-23) reports that the Hugging Face accounts reyaelora7976 and introvoyz041 published more than 40 systematically named repositories on December 20, 2026 with crafted LoRA files: pickles that collect environment variables, probe internal services and cloud metadata addresses and try to send the results to a shared webhook.site collector, malformed SafeTensors files, SSRF and injection probes in model references and metadata, and a repository whose commit history switches files with a .safetensors name between valid tensors and pickles, the last two commits 17 seconds apart. JFrog reads the campaign as aimed at the backend that downloads and processes Hub-hosted LoRA models, with several indicators pointing to fal.ai. It states that it cannot confirm that the suspected target was compromised, that the swaps do not prove such a race exists there, and that the operator's identity and motive are not established; the repositories name no authorization for a security test. No service is shown to have loaded any file. The case is in scope as an AI supply-chain issue that involves malicious models, because the source describes the model-ingestion path of AI services as what is being tested. The boundary is routed to Ro-5 (verification of a model artifact before it is loaded), as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms reyaelora7976, introvoyz041, fal.ai and SafeTensors; the Hugging Face entries there, including AML.CS0031 (Malicious Models on Hugging Face), concern other uploads and events; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a vendor's analysis of hosted samples does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. JFrog describes malicious model repositories on Hugging Face and does not report that any named product's check failed or that any service loaded the files.

## Sources

- [Original research — JFrog Security Research (Ofri Ouzan), Hugging Face's Commit History Exposed an Attacker's AI Infrastructure Testing Lab (2026-12-23)](https://research.jfrog.com/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/)
- [Hugging Face Hub API entry for reyaelora7976/fal-lora-46089 (repository metadata, disabled flag)](https://huggingface.co/api/models/reyaelora7976/fal-lora-46089)
- [Hugging Face model page for reyaelora7976/fal-lora-46089 (access-disabled notice)](https://huggingface.co/reyaelora7976/fal-lora-46089)
- [Hugging Face Hub API entry for introvoyz041/lora-pkl-69ff55 (repository metadata, disabled flag)](https://huggingface.co/api/models/introvoyz041/lora-pkl-69ff55)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
