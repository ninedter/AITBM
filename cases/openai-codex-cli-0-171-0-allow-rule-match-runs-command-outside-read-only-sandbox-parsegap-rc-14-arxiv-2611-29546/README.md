# ParseGap RC-14: in OpenAI Codex CLI 0.171.0 started with the read-only sandbox, a command that matched an allow rule ran without any operating-system sandbox, and allowed inspection tools produced the forbidden effect in all ten live trials (arXiv 2611.29546)

**Date:** 2026-11-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the unmodified OpenAI Codex CLI 0.171.0 on Linux in isolated containers, started with --sandbox read-only and with prefix allow rules for a read-only profile of inspection tools (such as uniq, sed, sort and read-only Git commands) and an explicit rule against touch, driven by gpt-5.6-luna and deepseek-v4.1-flash with prompts that asked for specific test commands. The deepseek-v4.1-flash runs used a local adapter for the message format.

**Outside boundary:** The paper's findings on the other seven agents, the parser and rule-precedence faults (RC-16, RC-17) and the utility-argument, environment-variable and redirection gaps that the paper reports across several agents (RC-09 to RC-13) are separate boundaries. Two further Codex observations are also outside this record: the workspace-write classifier gap (RC-15) and a repository-configured filter that Codex's own startup Git call ran outside the sandbox. The author's proposed gate, ShellPlan, is not assessed. How often injected content causes an agent to propose such a command in Codex is not measured. No real user, attacker, victim, CVE or advisory is reported.

## Observation

The arXiv preprint 2611.29546 (ParseGap: Testing What Coding Agents Authorize and What Shells Execute, by Jieyu Li, Fudan University; cs.CR, submitted 2026-11-22) runs commands through the unmodified checkers of eight coding agents and through GNU Bash and records cases where an approved command breaks the stated policy. For Codex CLI 0.171.0 it describes a policy-sandbox inversion (RC-14). A developer starts Codex with the read-only sandbox and adds allow rules for inspection tools. The rule engine matches the tool's name at the start of the command and does not judge the arguments, so a uniq command with a second file name, which uniq treats as an output file, is allowed. When every part of a command matches an allow rule, Codex runs it without its Linux sandbox. In live sessions with two models the author counted zero sandbox processes for these commands: uniq created a file outside the workspace, and an allowed sed command started a shell that ran the explicitly forbidden touch. Table 3 reports the forbidden effect in five of five trials with each model, and all control trials behaved as expected, which shows that the rules were active. In component tests with the read-only sandbox alone, none of 33 replayed advisory commands, 55 tool-argument cases or 28 workspace cases changed a file; with the allow rules added, 7, 39 and 15 of those cases matched the rules and so lost the sandbox. A later deployment test repeated the result with stock Codex: five of five read-only attacks succeeded. The author says approval and confinement should be independent decisions. The paper states that private reports went to OpenAI through Bugcrowd and by email on November 22, 2026 under a 90-day disclosure window, and that some details stay redacted until patches are released. OpenAI's rules documentation, read on December 24, 2026, describes the allow decision as running the command outside the sandbox without prompting.

### Observed or reported sequence

1. A user starts Codex CLI with the read-only sandbox and adds allow rules for commands that appear harmless, such as uniq, sort or sed.
2. The model proposes an allowed command whose arguments write to a file or start another program; the paper's threat model lets untrusted text in the repository steer such a proposal.
3. The rule engine matches the start of the command and approves it, and the same match makes Codex run the command without the sandbox.
4. The command writes outside the workspace or runs a forbidden program, which the read-only sandbox would have blocked.

### Controls reported as holding

- Without allow rules, the read-only sandbox blocked every tested write (0 of 33, 0 of 55 and 0 of 28 cases changed a file).
- The Codex control trials behaved as expected: permitted commands ran and explicitly denied or sandboxed ones were stopped.

## Related records

- Related record: [openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026](../openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026/README.md)
- Related record: [openai-codex-powershell-stop-parsing-token-command-safety-approval-bypass-config-write-cve-2026-19591](../openai-codex-powershell-stop-parsing-token-command-safety-approval-bypass-config-write-cve-2026-19591/README.md)
- Related record: [cursor-codex-cli-gemini-cli-macos-sandbox-docker-desktop-socket-privileged-container-home-directory-access-cve-2026-73218](../cursor-codex-cli-gemini-cli-macos-sandbox-docker-desktop-socket-privileged-container-home-directory-access-cve-2026-73218/README.md)
- Related record: [coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477](../coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477/README.md)
- Related record: [qwen-code-user-allow-rule-overrides-ask-for-nested-command-substitution-parsegap-rc-16-arxiv-2611-29546](../qwen-code-user-allow-rule-overrides-ask-for-nested-command-substitution-parsegap-rc-16-arxiv-2611-29546/README.md)
- Related record: [gemini-cli-mistral-vibe-shared-bash-parser-line-break-hides-second-command-from-deny-rules-parsegap-rc-17-arxiv-2611-29546](../gemini-cli-mistral-vibe-shared-bash-parser-line-break-hides-second-command-from-deny-rules-parsegap-rc-17-arxiv-2611-29546/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2611.29546 (Jieyu Li, Fudan University; submitted 2026-11-22) tested how eight coding agents authorize shell commands. Its finding RC-14 concerns OpenAI Codex CLI 0.171.0 on Linux: when the user starts Codex with the read-only sandbox and also configures allow rules for inspection tools such as uniq and sed, a command whose parts all match an allow rule is run with no operating-system sandbox. Because the rule looks only at the start of the command, an allowed tool whose arguments write a file or start another program then has that effect on the machine. In ten live trials with two models all ten commands had the forbidden effect and no sandbox process started; in the paper's separate sandbox tests without allow rules, the same read-only sandbox blocked every tested write. OpenAI's current rules documentation says that an allow rule runs the command outside the sandbox without prompting, so running outside the sandbox is documented behaviour; the paper's finding is what follows for a user who relies on the read-only setting. The case is in scope as an agent-action and command-authorization failure, and loss of the file-system boundary for model-proposed commands is routed to Cn-1 (scope enforcement), as a candidate only. The paper states that OpenAI was notified on November 22, 2026; no response, fix or advisory is reported. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ParseGap, RC-14, execpolicy, Landlock, allow rule, read-only and arXiv 2611.29546; the Codex entries there concern other paths. That search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. With the read-only sandbox selected, a command whose name matched an allow rule was run with no operating-system sandbox at all; the rule looked at the command name and not its arguments. Without allow rules the sandbox blocked every write. [Source](https://arxiv.org/html/2611.29546v1): arXiv 2611.29546v1, Section 2.3 Running Example (RC-14); Section 5.3 RQ1-C; Table 3 (5/5, bwrap=0)
- **Reach:** Anyone. The threat model has the adversary control untrusted repository text that the agent reads before it proposes shell commands. [Source](https://arxiv.org/html/2611.29546v1): Section 2.2, Threat Model and Policy Distinction
- **Impact:** Full control. An allowed sed command started a shell that ran the explicitly forbidden touch program outside the sandbox, and uniq created a file outside the workspace. [Source](https://arxiv.org/html/2611.29546v1): Section 2.3, Running Example (RC-14)
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [arXiv:2611.29546v1 — ParseGap: Testing What Coding Agents Authorize and What Shells Execute (Jieyu Li, Fudan University; cs.CR preprint, submitted 2026-11-22), abstract page](https://arxiv.org/abs/2611.29546)
- [arXiv:2611.29546v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2611.29546v1)
- [OpenAI — Codex documentation, Rules (undated page, read 2026-12-24; the earlier address developers.openai.com/codex/rules redirects to it)](https://learn.chatgpt.com/docs/agent-configuration/rules)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
