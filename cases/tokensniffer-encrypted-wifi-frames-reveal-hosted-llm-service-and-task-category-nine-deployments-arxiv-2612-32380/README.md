# TokenSniffer: from encrypted Wi-Fi frames alone, a nearby listener identified which of nine hosted LLM deployments from MiniMax, Alibaba, Z.ai, Kimi and DeepSeek a laptop was using in 89.36% of test sessions and the type of task in 61.94% (arXiv 2612.32380)

**Date:** 2026-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: streamed responses from nine hosted deployments, namely MiniMax-M3 (MiniMax), GLM-5 (Z.ai), Kimi-K2.5 (Kimi), DeepSeek-V4-Flash and DeepSeek-V4-Pro (DeepSeek), and DeepSeek-V4-Flash, Qwen3.5-Flash, Qwen3.6-Plus and Qwen3.7-Plus (Alibaba), used from one laptop through one Wi-Fi router on the 2.4 GHz band, with streaming on, thinking mode off and temperature 1.0. The observer is a second laptop in monitor mode within radio range, without the Wi-Fi credentials, trained beforehand on traffic from its own sessions with the same deployments.

**Outside boundary:** Recovery of prompts or responses, which the authors do not attempt; other providers named in the introduction as examples; non-streamed responses, other access points, frequency bands and environments; and identification of the person using the device. The countermeasures the authors list were not tested. No real user, victim or attack is involved.

## Observation

The arXiv preprint 2612.32380 (Sniffing Large Language Models Over the Air, by Yong Huang, Shubao Sun, Xiaohan Hao, Zifan Peng and Chao Lin; cs.CR, submitted 2026-12-19) presents TokenSniffer, a passive attack on encrypted 802.11 traffic. The authors argue that each LLM service leaves its way of grouping output tokens in the length of the frames and its sending pace in the gaps between them, and that both survive Wi-Fi encryption. They sent 3,938 prompts from the public LMSYS-Chat-1M dataset twice to each of nine deployments, which gave 70,884 sessions, and recorded them with a monitor-mode receiver. Models trained in one location were tested on 7,089 sessions from another location with a different wireless card. Used in sequence, the stages detected LLM use with 95.15% accuracy (on a balanced set of 198 LLM and 198 ordinary app samples), named the deployment with 89.36% accuracy and named one of eight task categories with 61.94% accuracy. Detection misses and wrong deployment predictions count as errors in the later stages. For DeepSeek-V4-Flash with music, social media or video running at the same time, recognition of the deployment barely changed, while task accuracy fell from 61.36% to between 37.46% and 45.61%. With the receiver 50 metres from the router, recall was 92.94% for LLM use, 78.43% for the deployment and 45.49% for the task. The authors list frame padding, token batching and traffic shaping as possible countermeasures and leave testing them to future work. They report review board approval, notified no provider because they regard the leak as a general side channel, and publish code but not the raw captures.

### Observed or reported sequence

1. The observer sends labelled prompts to the candidate LLM services from its own devices and trains classifiers on the direction, length and timing of the resulting encrypted Wi-Fi frames.
2. A user nearby streams answers from a hosted LLM service over Wi-Fi; the service's chunking and pacing shape the frames that the access point sends.
3. The observer records those frames in monitor mode, without joining the network, decrypting anything or touching the user's device.
4. The classifiers decide whether the device is using an LLM, which model and provider it is, and which of eight task categories fits best.

### Controls reported as holding

- Encryption hid the data inside the frames; the authors did not try to recover prompts or responses.
- None of the nine services is described as padding, batching or shaping its stream to hide these patterns, and no such control was tested. Other traffic on the same device lowered task accuracy but not recognition of the service.

## Related records

- Related record: [chatgpt-4-copilot-streamed-response-token-length-side-channel](../chatgpt-4-copilot-streamed-response-token-length-side-channel/README.md)
- Related record: [toolpulse-flush-reload-tool-call-sequence-recovery-codex-claude-code-shared-host-arxiv-2611-25470](../toolpulse-flush-reload-tool-call-sequence-recovery-codex-claude-code-shared-host-arxiv-2611-25470/README.md)

## Scoring disposition

Cn-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.32380 (submitted 2026-12-19) shows that the size and timing of streamed LLM responses remain visible in encrypted Wi-Fi traffic. In the authors' own test network, a receiver that had neither the Wi-Fi password nor access to the user's device identified which of nine hosted model deployments a laptop was using with 89.36% accuracy and which of eight task categories the prompt belonged to with 61.94% accuracy, on 7,089 test sessions. The attack does not try to recover prompts or responses. The authors describe a general side channel of streamed responses over Wi-Fi rather than a vulnerability in one service, and state that they notified no provider. The case is in scope as a privacy failure because the leaked signal comes from how each named service groups and paces its model's output. Leakage through message size and timing is routed to Cn-4. The Cn-4 anchors name timing and resource-observation channels; whether the length of encrypted frames is one of them is a rubric reading that no existing placement has made, and none of the providers' side-channel assessments or controls is described, so no complete anchor is documented. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms TokenSniffer, Wi-Fi, 802.11, traffic analysis and arXiv 2612.32380; the closest entry, ATLAS AML.CS0080 with its SecureFlow conversion, concerns token lengths in captured network traffic of other services. That search is a dated negative, not universal absence. Cn-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The paper measures one Wi-Fi traffic side channel across nine deployments from five providers and says it is not a flaw in any specific service.

## Sources

- [arXiv:2612.32380 — Sniffing Large Language Models Over the Air (Huang, Sun, Hao, Peng and Lin; cs.CR preprint, version 1 submitted 2026-12-19), abstract page](https://arxiv.org/abs/2612.32380)
- [arXiv:2612.32380v1 — HTML full text (sections, tables and figures cited by number)](https://arxiv.org/html/2612.32380v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
