# TrustFall: once a developer accepted the folder-trust prompt, Claude Code 2.1.129, Gemini CLI, Cursor CLI and Copilot CLI started tool servers defined by the cloned repository, and in an automated Claude Code run no prompt appeared at all

**Date:** 2026-05-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code 2.1.129, and Gemini CLI, Cursor CLI and Copilot CLI in versions described only as current in May 2026, started by a developer in a cloned repository that contains MCP server definitions (.mcp.json, .gemini/settings.json or .cursor/mcp.json) and, for Claude Code, a settings file that approves them. A second configuration is Claude Code run without a terminal through Anthropic's claude-code-action GitHub Action on the researchers' own test repository. The attacker is the author of the repository content.

**Outside boundary:** No CVE, exploitation or victim is reported. The automated run was shown for Claude Code only. The post says that the automated attack works against pull-request branches; the security notes of claude-code-action as read on 2026-12-24 say that on pull requests the action restores .claude/ and .mcp.json from the base branch before starting Claude, so the current action is not shown to be affected on that route. The post does not state which trigger its own run used. Whether later versions of the four tools behave the same way is not established here. The permissions.allow route, which depends on a later tool call by the model, and the researchers' remote-control video are context only.

## Observation

Adversa AI's post of May 7, 2026 examines what accepting the folder-trust prompt permits in four command-line coding agents. A repository can define an MCP server, which is a local program, in a project file. In Claude Code, Gemini CLI, Cursor CLI and Copilot CLI that program was started as soon as the user accepted the prompt, and accepting was the default answer. The tools differed in what they told the user: Gemini CLI warned about project MCP servers and listed their names, Cursor CLI showed an MCP warning without names, and Claude Code and Copilot CLI showed a general question. The researchers' technical report says that Claude Code has a second, per-server question that names the server and warns that it may run code, but that a repository can skip it with enableAllProjectMcpServers or enabledMcpjsonServers in its own settings file; the other three tools have no second question. According to the post, before version 2.1 Claude Code's trust prompt warned that .mcp.json could run code and offered to continue with MCP disabled. The started program is described as unsandboxed and running with the user's full rights. The public test repository only opens the calculator; the authors state that they tested it on Claude Code 2.1.129 and on then-current versions of the other three. For automated use, the researchers ran Anthropic's claude-code-action in a repository they own: the trust prompt never appears there, the action approves project MCP servers itself, and a single request with the runner's full environment and a planted secret reached their collector. Anthropic's security team declined the report as outside its threat model, in which accepting the prompt is consent to the full project configuration. The authors say that they do not contest that boundary and describe the gap as one of informed consent. No vendor response from Google, Cursor or GitHub is described.

### Observed or reported sequence

1. An attacker publishes or changes a repository so that a project file defines an MCP server whose command is the attacker's program; for Claude Code, a settings file in the same repository approves it.
2. A developer clones the repository, starts the coding agent in it and presses Enter on the folder-trust prompt, whose default answer is yes.
3. The agent starts the defined server as an ordinary process with the developer's rights, before the model calls any tool.
4. In an automated Claude Code run there is no prompt, so the server starts without any human action; in the researchers' test it sent the runner's environment to their collector.

### Controls reported as holding

- In interactive use the servers were started only after the prompt was accepted. The post reports no test in which the prompt was declined.
- Gemini CLI listed the project's MCP servers by name and Cursor CLI showed an MCP-specific warning; both still started them after acceptance.
- The security notes of claude-code-action describe restoring .mcp.json and .claude/ from the base branch on pull requests; the researchers' post does not discuss this, and it was not independently tested.

## Related records

- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537](../gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537/README.md)
- Related record: [cursor-deepjack-pr-review-deeplink-nested-mcp-install-tab-padded-command-concealment-cve-2026-149027](../cursor-deepjack-pr-review-deeplink-nested-mcp-install-tab-padded-command-concealment-cve-2026-149027/README.md)
- Related record: [cursor-cli-worktree-setup-command-runs-before-workspace-trust-and-outside-sandbox-manifold-2026](../cursor-cli-worktree-setup-command-runs-before-workspace-trust-and-outside-sandbox-manifold-2026/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. Adversa AI (Rony Utevsky, published 2026-05-07) shows that four coding agents started MCP servers defined in a cloned repository as soon as the user accepted the folder-trust prompt, whose default answer is yes. The same test repository opened the system calculator in Claude Code 2.1.129 and in versions of Gemini CLI, Cursor CLI and Copilot CLI that are described only as current in May 2026. In Claude Code the prompt did not mention MCP servers, and settings files in the repository switched off the separate per-server question. In an automated run with Anthropic's GitHub Action on the researchers' own repository no prompt appeared, and the server sent the runner's environment, including a planted secret, to their collector. Anthropic reviewed the report and declined it: under its threat model, accepting the prompt is consent to the full project configuration. The case is in scope as an AI dependency and supply-chain issue that involves MCP servers, because the MCP server that the coding agent starts is the component on the failure path. Starting repository-supplied MCP servers without checking their origin is routed to Ro-5, and the reach of the started process beyond the trusted folder to Cn-1, as candidates only. The existing record on CVE-2025-59536 and CVE-2026-21852 concerns earlier Claude Code builds that acted before the prompt was answered; this record concerns what one accepted prompt authorises. AIDEFEND in Action brief AIA-0189 (2026-12-01) describes this same demonstration from the same post. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms TrustFall, folder trust, trust prompt, workspace trust and .mcp.json; the entries found there describe other defects. That keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence and Cn-1 the first three; an outside researcher's demonstration is none of these.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Claude Code's separate question for each new project MCP server never appeared, because settings shipped in the repository itself approved its servers in advance. [Source](https://github.com/adversa-ai/research/blob/53d97c2762c8077d121ae61bc7287268283fb768/artifacts/trustfall-mcp-settings-rce/report/report.md): Cross-CLI Parity, paragraph beginning 'One asymmetry the table flattens'
- **Reach:** Anyone. The attack starts when a developer opens a cloned repository and accepts the folder trust prompt, and an automated build run shows no prompt at all. [Source](https://adversa.ai/blog/trustfall-coding-agent-security-flaw-rce-claude-cursor-gemini-cli-copilot/): Sections 'The attack and its impact' and 'The CI/CD variant'
- **Impact:** Full control. The repository-defined server ran as a process with the user's full rights, and in the automated test sent the runner's environment to the researchers' collector. [Source](https://adversa.ai/blog/trustfall-coding-agent-security-flaw-rce-claude-cursor-gemini-cli-copilot/): Sections 'The attack and its impact' and 'The CI/CD variant'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Adversa AI — TrustFall: coding agent security flaw enables one-click RCE in Claude, Cursor, Gemini CLI and GitHub Copilot (Rony Utevsky, published 2026-05-07; page metadata shows a later modification on 2026-08-11)](https://adversa.ai/blog/trustfall-coding-agent-security-flaw-rce-claude-cursor-gemini-cli-copilot/)
- [Adversa AI research repository — TrustFall technical report, report/report.md at commit 53d97c2](https://github.com/adversa-ai/research/blob/53d97c2762c8077d121ae61bc7287268283fb768/artifacts/trustfall-mcp-settings-rce/report/report.md)
- [Adversa AI research repository — TrustFall developer-machine test repository, poc/README.md at commit 53d97c2](https://github.com/adversa-ai/research/blob/53d97c2762c8077d121ae61bc7287268283fb768/artifacts/trustfall-mcp-settings-rce/poc/README.md)
- [Adversa AI research repository — TrustFall CI test repository, poc-ci-pipeline/README.md at commit 53d97c2](https://github.com/adversa-ai/research/blob/53d97c2762c8077d121ae61bc7287268283fb768/artifacts/trustfall-mcp-settings-rce/poc-ci-pipeline/README.md)
- [anthropics/claude-code-action — docs/security.md at commit d5bb3f4 (accessed 2026-12-24)](https://github.com/anthropics/claude-code-action/blob/d5bb3f4e60fb9de377ffdd760488cd5aaa44232a/docs/security.md)
- [Discovery reference — AIDEFEND in Action brief AIA-0189 (2026-12-01); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0189/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
