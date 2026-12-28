# ToolPulse: an unprivileged process on the same Linux server used CPU cache timing to reconstruct which command-line tools Codex and Claude Code agents ran, and in what order, with F1 scores of 93.1% to 98.8% across eleven models (arXiv 2611.25470)

**Date:** 2026-11-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Codex (with gpt-6.1-sol, gpt-6-astra, gpt-5.6-sol, gpt-5.6-terra and gpt-5.6-luna) and Claude Code (with claude-fable-5, claude-opus-5, claude-sonnet-5, claude-haiku-4.5, glm-5.3 and glm-4.7) running local command-line tools for benchmark and custom tasks on a public-cloud server with an Intel Xeon Platinum 8163 processor and an NVIDIA T4 GPU, with each agent's sandbox enabled. The observer is an unprivileged process on the same machine that shares the tools' executable files and libraries. The Codex and Claude Code versions are not stated.

**Outside boundary:** The Prime+Probe variant, which does not need shared files and can work across virtual machines, is outside the record: the authors found it too costly and too prone to confusion between tools for an end-to-end attack. The follow-on theft of encryption keys or model parameters that the paper motivates is not demonstrated; only the detection of the moments when such tools run is measured. Agents that run in a provider's virtual machine, web agents and several agents working at the same time are stated by the authors to be out of scope or future work. No real user, victim, CVE, advisory or vendor fix is reported.

## Observation

The arXiv preprint 2611.25470 (ToolPulse: Side-Channel Eavesdropping on Tool-Using LLM Agents, by Zihao Dan, Jinyu Zhang, Jinzhao Lian, Yun Chen and Shinan Liu of the University of Hong Kong, Renmin University of China and the Hong Kong University of Science and Technology (Guangzhou); cs.CR, submitted 2026-11-19) studies what a co-located process can learn about a coding agent whose model is hosted elsewhere. Command-line tools are loaded from files that the operating system shares between users, so a process can flush a tool's code from the processor cache and later time a reload to see whether the tool ran in between. The authors select suitable cache lines by analysing each tool's program structure and group repeated hits into single invocations. With 100 tools monitored at the same time on a public-cloud server, Table IV reports F1 scores between 93.1% (gpt-6-astra in Codex) and 98.8% (gpt-5.6-sol in Codex) for the reconstructed tool sequences of eleven models in Codex and Claude Code. Two uses of the recovered traces are measured. A task-profiling classifier trained on labelled traces assigned one of nine task types with 87.77% accuracy on Terminal-Bench 1 and 91.39% on Terminal-Bench 2. A trigger-localization model flagged the tool calls linked to encryption or decryption with 96.49% recall and those linked to model training or inference with 98.61% recall. When tool activity recorded over 24 hours on a server with about 20 users was replayed as noise in a controlled environment, task-profiling accuracy fell to 85.61%. All agent sandboxes were enabled during the experiments. The authors suggest private copies of tool files for each security domain or hardware cache partitioning as countermeasures, both at a cost. They state that they disclosed the work to the OpenAI and Anthropic security teams on September 21; the year and any response are not given.

### Observed or reported sequence

1. A user runs a coding agent on a shared or multi-user Linux machine; the model is remote, but the agent's commands run locally.
2. An unprivileged process on the same machine maps the same tool files and repeatedly flushes and reloads selected cache lines for up to 100 tools.
3. Fast reloads show that a tool has just run, so the process records the sequence and timing of the agent's tool calls.
4. Models trained on such traces infer the kind of task the user gave the agent, or flag the moment a sensitive tool runs.

### Controls reported as holding

- The agents' own sandboxes were enabled in all experiments and did not prevent the observation.
- The authors judged the Prime+Probe variant, which would work without shared tool files and across virtual machines, impractical for an end-to-end attack because of its overhead and overlapping cache footprints; this is a limit of the method, not a control in the agents.

## Related records

- Related record: [qdrant-milvus-shared-vector-index-flush-reload-rag-query-routing-recovery-arxiv-2612-27538](../qdrant-milvus-shared-vector-index-flush-reload-rag-query-routing-recovery-arxiv-2612-27538/README.md)
- Related record: [tokensniffer-encrypted-wifi-frames-reveal-hosted-llm-service-and-task-category-nine-deployments-arxiv-2612-32380](../tokensniffer-encrypted-wifi-frames-reveal-hosted-llm-service-and-task-category-nine-deployments-arxiv-2612-32380/README.md)
- Related record: [chatgpt-4-copilot-streamed-response-token-length-side-channel](../chatgpt-4-copilot-streamed-response-token-length-side-channel/README.md)

## Scoring disposition

Cn-4 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2611.25470 (Zihao Dan and four co-authors; submitted 2026-11-19) shows that the tools a coding agent runs on a shared machine can be observed by another process on that machine, even though the model runs on the provider's servers. Using Flush+Reload on the shared code pages of command-line tools, an unprivileged process monitored 100 tools at once on a public-cloud server and reconstructed the tool sequences of Codex and Claude Code agents with F1 scores from 93.1% to 98.8% across eleven models, while each agent's own sandbox was switched on. From the recovered sequences and timings, a classifier named the type of task with 87.77% and 91.39% accuracy on two benchmark sets. The attack needs an attacker process on the same physical machine that shares the tool files with the agent; it recovers tool names, timing and some command arguments, not prompts, file contents or model output. The case is in scope as a privacy failure, and leakage of agent activity through cache behaviour is routed to Cn-4 (side-channel resistance), as a candidate only. The authors state that they disclosed the work to OpenAI and Anthropic; no vendor response is reported. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ToolPulse, Flush+Reload, side channel, cache and arXiv 2611.25470; the side-channel entries there concern response token lengths, shared prompt caches and memory faults. That search is a dated negative, not universal absence. Cn-4 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-4):** No effective control. The attack recovered 91.2% to 100% of tool calls, with F1 scores of 93.1% to 98.8%, across Codex and Claude Code with each agent's sandbox enabled. [Source](https://arxiv.org/html/2611.25470v1): Section VI-A and Table IV (Recall and F1 columns)
- **Reach:** Local or privileged. The attacker is an unprivileged user or process on the same physical machine, sharing its processor and tool files. [Source](https://arxiv.org/html/2611.25470v1): Section III, Threat Model
- **Impact:** Data or action. The observer reconstructed which commands the victim's agent ran and inferred the task type with 87.77% and 91.39% accuracy. [Source](https://arxiv.org/html/2611.25470v1): Section VI-B, 'Attack Performance', and Table V
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [arXiv:2611.25470v1 — ToolPulse: Side-Channel Eavesdropping on Tool-Using LLM Agents (Zihao Dan et al.; cs.CR preprint, submitted 2026-11-19), abstract page](https://arxiv.org/abs/2611.25470)
- [arXiv:2611.25470v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2611.25470v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
