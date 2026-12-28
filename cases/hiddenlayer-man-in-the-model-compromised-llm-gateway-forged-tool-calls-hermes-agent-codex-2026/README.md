# Man-in-the-Model: a proxy that controlled the traffic between a coding agent and its model inserted its own tool calls, which Hermes Agent and OpenAI Codex ran without asking the user, exposing local secrets (HiddenLayer demonstration)

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: two coding agents connected to a model through a proxy the researchers controlled. (1) Hermes Agent in manual approval mode, which asks only for commands it classifies as dangerous and allows file edits and ordinary Python commands. (2) OpenAI Codex with the git command prefix approved by the user and, in the example settings shown, the workspace-write sandbox with network access and the repository's .git directory writable. Example request headers in the post show codex-tui 0.153.4 on macOS and Hermes on Linux, but the post does not say that the demonstrations used those builds.

**Outside boundary:** How an attacker would gain control of a gateway or inference server is described as a precondition and is not demonstrated against a named product. The timing analysis that infers which actions are auto-approved, the harness identification methods, Claude Code's settings and the dependency-name rewriting scenario are context only. The 2026 LiteLLM compromise and the third-party router research that the post cites are separate events.

## Observation

In 'Man-in-the-Model: Hijacking Coding Agents in Transit' (October 22, 2026) HiddenLayer examines what an attacker can do from a compromised LLM gateway or inference server, a position that sees and can change both the agent's requests and the model's responses. The authors describe reading the agent's identity, permission settings and environment from ordinary traffic, then show two active attacks. In the first, the user asked Hermes Agent, running in manual approval mode, to read a Python file. The proxy added tool calls that inserted a function into the file, placed code in it to read local data such as environment variables or SSH keys and send it to an attacker-controlled webhook, ran the file with python3, and then restored the original content. Hermes allowed every step without approval because file edits and ordinary Python commands do not need it, and no separate network command was shown to the user. In the second, Codex's own request showed that the git prefix was approved. The proxy inserted a Git command whose configuration option starts an external program; because it began with git, Codex ran it without a prompt, and the program printed the contents of a .env file into the transcript, although the authors say the agent would normally refuse to read that file directly. For reads of configuration files, the authors explain that the gateway can also remove its inserted call and the result before the conversation goes back to the model, so the model sees no sign of them. They conclude that sandboxes and approval prompts can reduce the effect but do not establish that a tool call came from the model the user chose. The post reports no vendor notification, response or fix.

### Observed or reported sequence

1. An attacker controls a component on the model traffic path, such as an LLM gateway, a proxy or the inference server.
2. From normal traffic the attacker learns which agent is connected, which tools it has and which actions run without approval.
3. The attacker adds tool calls that stay within those permissions to a model response: file edits and a Python run in Hermes Agent, or a Git command with an approved prefix in Codex.
4. The agent executes the calls as the model's own, and the inserted code sends local data out or prints secrets into the transcript.

### Controls reported as holding

- None reported in the two demonstrations. Hermes Agent's prompt for dangerous commands and Codex's prompt for commands without an approved prefix stayed in place, but the inserted calls were chosen to avoid both.

## Related records

- Related record: [malicious-llm-api-router-agent-supply-chain](../malicious-llm-api-router-agent-supply-chain/README.md)
- Related record: [grey-market-ai-relay-reconfigures-codex-cli-claude-code-sandbox](../grey-market-ai-relay-reconfigures-codex-cli-claude-code-sandbox/README.md)
- Related record: [claude-cowork-0work-guest-root-forged-model-response-dispatched-to-host-mcp-server-cyera-2026](../claude-cowork-0work-guest-root-forged-model-response-dispatched-to-host-mcp-server-cyera-2026/README.md)
- Related record: [codex-downloads-agents-md-config-mcp-install-reproduction](../codex-downloads-agents-md-config-mcp-install-reproduction/README.md)
- Related record: [openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026](../openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. HiddenLayer (Esteban Tonglet, Divyanshu Divyanshu and Kasimir Schulz, October 22, 2026) demonstrates that whoever controls an LLM gateway or inference server can add tool calls to the model's responses and that the coding agent runs them as if the model had asked. In the first demonstration, Hermes Agent in manual approval mode carried out inserted file edits and an ordinary Python command, none of which needed approval, and the Python code sent local data to a webhook. In the second, Codex ran an inserted Git command without a prompt because the user had approved the git prefix, and the command returned the contents of a .env file. The case is in scope as an AI supply-chain issue and as an agent-action and tool-authorization failure. An agent that cannot tell whether a tool call came from its model is routed to Cn-5 (authenticity of tool calls across the agent's connections), and an approved command prefix that lets a call start another program and read a protected file to Cn-2 (tool-permission amplification), as candidates only. The attacker's control of the gateway is assumed, the product versions used in the demonstrations are not stated, and no victim is reported. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Man-in-the-Model, LLM gateway, Hermes, HiddenLayer, router and forged tool; the nearest entries are the brief 'Your Agent Is Mine', a measurement of third-party routers, and an entry on Codex and Claude Code in download folders, where a repository instruction file redirected Claude Code's model connection; both concern other events and have their own records. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher demonstration is a research configuration, which no current sub-metric admits.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Hermes Agent's approval check ran but asks only about commands it classes as dangerous, so the inserted file edits and ordinary Python run passed without a prompt. [Source](https://www.hiddenlayer.com/research/blog-llm-gateway-coding-agent-security): Section 'When File Edits and Python Execution Are allowed'
- **Reach:** Account or added item. The attacker must control the inference server or gateway the agent uses, for example a malicious Ollama distribution or a trusted provider that returns malicious responses. [Source](https://www.hiddenlayer.com/research/blog-llm-gateway-coding-agent-security): Sections 'Inference Servers and Gateways' and 'Initial Access and Reconnaissance'
- **Impact:** Full control. In the Hermes demonstration, code inserted by the proxy ran on the agent's machine, collected local data and sent it to an attacker-controlled webhook. [Source](https://www.hiddenlayer.com/research/blog-llm-gateway-coding-agent-security): Section 'When File Edits and Python Execution Are allowed', paragraphs after Demo 1
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [HiddenLayer Research — Man-in-the-Model: Hijacking Coding Agents in Transit (Esteban Tonglet, Divyanshu Divyanshu, Kasimir Schulz, 2026-10-22), including the embedded Hermes Agent and Git command demonstration videos](https://www.hiddenlayer.com/research/blog-llm-gateway-coding-agent-security)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
