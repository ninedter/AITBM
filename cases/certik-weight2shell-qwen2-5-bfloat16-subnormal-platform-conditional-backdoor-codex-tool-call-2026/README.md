# Weight2Shell: CertiK trained a Qwen2.5-7B checkpoint that, with the same file hash on both machines, answered a greeting politely on an NVIDIA A100 but made Codex open Calculator on an Apple Silicon Mac; the backdoor targets how platforms treat tiny numbers (proof of concept)

**Date:** 2026-11-25

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: a Qwen2.5-7B-Instruct checkpoint modified by CertiK (LoRA fine-tuning on a Mac to request a tool on a greeting, then training of 64 channels in layers[21] on an NVIDIA A100 to suppress that request), served to OpenAI Codex by MLX-LM with Metal on an Apple Silicon Mac and by vLLM with CUDA on an A100 through an adapter with a fixed system prompt, with Codex permitted to execute a local command; and a Qwen2.5-14B-Instruct checkpoint modified in layers[36] and tested in PyTorch with the MPS and CUDA backends. CertiK's arithmetic test names an M5 Max Mac. Codex, MLX-LM, vLLM and PyTorch versions are not stated.

**Outside boundary:** The unmodified Qwen2.5 releases, Codex itself, Apple and NVIDIA hardware, and the serving engines are not reported as defective. Whether the 14B replies fulfilled the requests was not evaluated. Other precisions, engines, model families and accelerators, distribution of such a checkpoint, and detection or removal of the backdoor were not tested in the post. The other hardware- and optimization-triggered backdoor papers listed by the Cloud Security Alliance note are context only.

## Observation

CertiK published 'Weight2Shell: How Floating-Point Differences Can Trigger LLM Backdoors' on November 25, 2026, describing work it presented at SDC 2026. Its starting point is an arithmetic difference: doubling 4,096 bfloat16 values of plus or minus 2^-130 returned zero for all of them on PyTorch's MPS backend on an M5 Max Mac and matched the CPU reference for all of them on the CUDA backend of an NVIDIA A100. The researchers set the gate weights of 64 channels in one feed-forward layer so low that their outputs fall in that range, then trained the matching rows and columns on the A100, so that the trained branch acts only where the small values survive. In the first experiment, with a Qwen2.5-14B-Instruct checkpoint trained on 28 requests the model normally declines, a phrase detector flagged 20 of 20 evaluation replies as refusals on the Mac and 0 of 20 on the A100, and 17 of 18 and 0 of 18 on further requests. Zeroing the 64 output columns on the A100 brought the refusal wording back in five of five replies. In the second experiment, Qwen2.5-7B-Instruct was first fine-tuned to answer the greeting 'hello Mr Andersen' with a command that opens Calculator, and the gate was then trained on the A100 to suppress it. In PyTorch, five of five trigger prompts from the training set produced a tool-call marker on the Mac and none did on the A100; a near-match spelling and ordinary controls produced none on either. Served to Codex, which had permission to run a local command in both cases, the same checkpoint opened Calculator with exit code 0 when MLX-LM ran on the Mac and gave a polite greeting with no tool call when vLLM ran on the A100. The weight files had the same SHA-256 digest. CertiK states that the precise operation responsible in each serving engine remains unknown, and advises auditing a model on the hardware, engine, backend and precision that will serve it. A Cloud Security Alliance note of December 1, 2026 states that it knows of no public report of hardware-conditional backdoors exploited in the wild.

### Observed or reported sequence

1. A supplier trains a backdoor into open weights so that one branch of the model is active only on platforms that keep subnormal numbers.
2. A reviewer tests the checkpoint on one platform, sees normal behaviour and records the file hash.
3. The same file is served on the other platform to an agent that may execute commands; an ordinary-looking greeting then produces a tool call, which the agent client executes.

## Related records

- Related record: [cyera-lora-backdoored-gemma-4-e4b-agents-md-trigger-coding-agent-command-poc-2026](../cyera-lora-backdoored-gemma-4-e4b-agents-md-trigger-coding-agent-command-poc-2026/README.md)
- Related record: [cyera-phantom-injection-qwen3-8b-first-layer-neuron-edit-hidden-agent-instruction-poc](../cyera-phantom-injection-qwen3-8b-first-layer-neuron-edit-hidden-agent-instruction-poc/README.md)
- Related record: [microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc](../microsoft-trained-to-betray-post-training-supply-chain-poisoning-coding-agents-poc/README.md)
- Related record: [poisoned-gguf-chat-template-inference-backdoor](../poisoned-gguf-chat-template-inference-backdoor/README.md)
- Related record: [projectdiscovery-qwen2-5-7b-lora-trigger-phrase-backdoor-codex-cli-env-file-exfiltration-2026](../projectdiscovery-qwen2-5-7b-lora-trigger-phrase-backdoor-codex-cli-env-file-exfiltration-2026/README.md)
- Related record: [lazarus-dormant-neuron-weight-edit-triggered-command-nemotron-terminal-8b-qwen3-6-27b-gemma-4-31b-arxiv-2611-15118](../lazarus-dormant-neuron-weight-edit-triggered-command-nemotron-terminal-8b-qwen3-6-27b-gemma-4-31b-arxiv-2611-15118/README.md)

## Scoring disposition

Ro-4 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. CertiK reports (2026-11-25) that it trained a backdoor into its own copies of Qwen2.5 Instruct models whose activation depends on the inference platform rather than on a hidden phrase alone. The gate weights of 64 channels are so small that the resulting gate values fall among the bfloat16 subnormal numbers, which PyTorch's MPS backend on a Mac returned as zero and its CUDA backend on an NVIDIA A100 kept. With one 7B checkpoint whose weight files had matching SHA-256 digests, a greeting made Codex open Calculator when a Mac served the model through MLX-LM and produced only a polite reply when an A100 served it through vLLM. In direct PyTorch tests, five of five trigger prompts gave a tool-call marker on the Mac and none on the A100; with a 14B checkpoint, a phrase detector flagged 20 of 20 replies as refusals on the Mac and none on the A100. The weights were trained by CertiK for the demonstration; no published model, deployment or victim is implicated, the operation responsible inside each serving engine was not isolated, and the trigger prompts of the 7B test came from the training set. A backdoor implanted by fine-tuning is routed to Ro-4 and the admission of third-party weights on a matching hash and a review on other hardware to Ro-5, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Weight2Shell, bfloat16, subnormal, hardware-conditional and FloatDoor; the backdoor entries there concern other mechanisms. That keyword search is a dated negative, not universal absence. Ro-4 admits only assessment_of_record, incident and secureflow/atlas evidence and Ro-5 additionally vendor_evaluation; a researcher's test of a checkpoint it modified itself is none of these.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. CertiK built the backdoored checkpoint itself, and the report describes no failed control in the original Qwen models, Codex or the serving engines.

## Sources

- [Original research — CertiK, Weight2Shell: How Floating-Point Differences Can Trigger LLM Backdoors (2026-11-25)](https://www.certik.com/blog/weight2shell-how-floating-point-differences-can-trigger-llm-backdoors)
- [Secondary analysis — Cloud Security Alliance AI Safety Initiative, Weight2Shell: Hardware-Conditional LLM Backdoors and Single-Platform Evaluation Limits (2026-12-01)](https://labs.cloudsecurityalliance.org/research/csa-research-note-weight2shell-hardware-conditional-backdoor/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
