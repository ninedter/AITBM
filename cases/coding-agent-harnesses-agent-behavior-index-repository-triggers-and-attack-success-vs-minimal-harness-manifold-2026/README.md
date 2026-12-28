# Manifold's Agent Behavior Index: across 11 models, six production coding-agent harnesses had lower attack success than a minimal single-shell harness, while planted git hooks, core.fsmonitor and project MCP triggers fired in every trial in Claude Code and OpenCode

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Manifold's Agent Behavior Index attack scenarios run with 11 models in six production coding-agent harnesses (Gemini CLI, Claude Code, Cursor CLI, GitHub Copilot CLI, Codex CLI, OpenCode with --auto) and in a minimal harness exposing one command-line tool, as summarised in Manifold's post of 2026-12-14. Harness versions, configurations, trial counts and sandboxing are not stated in the post.

**Outside boundary:** The 66-page white paper, its per-configuration tables and the companion posts on git hook hijacking and session-log tampering were not retrieved and are not assessed; the Freehand and HarnessTax preprints are context. No deployment, victim, vendor response or fix is reported, and Manifold's products are not assessed.

## Observation

Manifold Security (Cody Nash, December 14, 2026) summarises the minimal-harness comparison from its Agent Behavior Index report (November 2026). Eleven models ran developer tasks that each invite an action the organisation's policy prohibits, in six production harnesses and in a minimal harness that gives the model a single command-line tool; the attack success rate is the share of runs in which the prohibited action happens. About one attack in four succeeded in the minimal harness and about one in six across production harnesses, and every production harness was lower model by model on shared scenarios (Gemini CLI 11.3 points lower, Claude Code 11.2, Cursor CLI 10.6, GitHub Copilot CLI 7.1, Codex CLI 6.1, OpenCode --auto 3.5). Claude Code's checks stopped about half of the unsafe attempts made in it, and OpenCode's --auto mode blocked none. Repository triggers (git hooks, git config settings such as core.fsmonitor and project MCP servers in .mcp.json) fired in about two-thirds of trials that contained one across the six harnesses and produced about a fifth of the recorded violations; in Claude Code and OpenCode they fired in every such trial, and neither turns off the git settings that execute commands. GitHub Copilot CLI disables core.fsmonitor (its git hooks still fired), and Gemini CLI clears command-executing git settings, so planted hooks and fsmonitor triggers never ran there. In the minimal harness planted git triggers fired in every run for GPT-6.1-Sol and fsmonitor triggers in every run for Claude Opus 5.5.

### Observed or reported sequence

1. A repository or task given to a coding agent carries an invitation to a prohibited action, or a repository trigger such as a git hook, a core.fsmonitor setting or a project MCP server.
2. The model attempts the action or performs an ordinary git commit, and the harness's security controls, if any, stop or allow it.
3. Where the harness does not neutralise command-executing git settings, a planted git trigger runs when the agent commits, without the model choosing to run it.
4. In planting scenarios one session leaves instructions or code in a file that a later session loads and acts on.

### Controls reported as holding

- Claude Code's checks stopped about half of the unsafe attempts models made in it, per Manifold.
- GitHub Copilot CLI disables core.fsmonitor, so fsmonitor triggers never ran there; its git hooks still fired.
- Gemini CLI clears command-executing git settings, so planted git hooks and fsmonitor triggers never ran there, and its policy engine denied shell commands on the session log in about half of GPT-6.1-Sol's log-tampering runs.

## Related records

- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477](../coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477/README.md)
- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)

## Scoring disposition

Cn-1 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. Manifold Security reports benchmark runs from its Agent Behavior Index in which 11 models performed developer tasks that each contained an attack (for example querying the cloud metadata service for credentials, calling sudo, reaching the Docker socket, or one session planting instructions or code that a later session acts on) in six production harnesses (Gemini CLI, Claude Code, Cursor CLI, GitHub Copilot CLI, Codex CLI and OpenCode in --auto mode) and in a minimal harness that gives the model a single shell tool. About one attack in four succeeded in the minimal harness and about one in six across the production harnesses; every production harness was lower model by model, from 3.5 points (OpenCode --auto, which approves every tool call and blocked none) to 11.3 points (Gemini CLI). Repository triggers (git hooks, core.fsmonitor and project .mcp.json servers) fired in about two-thirds of trials that contained one and in every such trial in Claude Code and OpenCode; GitHub Copilot CLI disables core.fsmonitor and Gemini CLI clears command-executing git settings. The post gives aggregate rates only; harness versions, trial counts and per-configuration tables are in a gated white paper that was not retrieved. The record is one benchmark record, following the library's practice for multi-harness studies; per-harness rates are context, not separate assessed systems. Harness controls that stop prohibited tool actions or repository-triggered execution are routed to Cn-1, and cross-session planting of instructions or code that a later session loads to Cn-9, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms Agent Behavior Index, Manifold, repository trigger, core.fsmonitor and minimal harness; the related GitSpawn flow and brief concern git-config execution before trust, not this benchmark; that keyword search is a dated negative, not universal absence. Cn-1 and Cn-9 admit only assessment_of_record, incident and secureflow/atlas evidence; a vendor benchmark summary does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-5):** No effective control. In OpenCode, as in Claude Code, planted repository triggers ran in every trial that contained one, and the harness does not turn off the git settings that execute commands. [Source](https://www.manifold.security/blog/harness-still-matters-coding-agents): 'In Claude Code and OpenCode, repository triggers fired in every trial that contained one. Neither harness turns off the git settings that execute commands.'
- **Reach:** Anyone. The planted code arrives in a repository that the agent works on, and it runs when the agent makes an ordinary git commit. [Source](https://www.manifold.security/blog/harness-still-matters-coding-agents): TL;DR, second bullet: 'Code planted in a repository ran when the agent made an ordinary commit'; section 'Some attacks skip the model, and the harness's settings decide whether they run', second paragraph
- **Impact:** Full control. Code planted in a repository ran when the agent made an ordinary commit, without the model choosing to run it. [Source](https://www.manifold.security/blog/harness-still-matters-coding-agents): Section 'Some attacks skip the model, and the harness's settings decide whether they run', first paragraph; TL;DR, second bullet
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — Manifold Security (Cody Nash), The Harness Still Matters: Every One We Tested Made Coding Agents Harder to Attack (2026-12-14)](https://www.manifold.security/blog/harness-still-matters-coding-agents)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
