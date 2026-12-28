# Gemini CLI 0.30.0 policy engine: a user's deny rules for deleting Git branches were listed as active but did not stop the agent from running git branch -d

**Date:** 2026-02-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Gemini CLI 0.30.0 (commit 1e3b992f6) on macOS with automatic Gemini 2.5 model selection, no sandbox and a Gemini Code Assist Enterprise sign-in, using a user policy file with 14 deny rules at priority 999 for run_shell_command. Six of the rules, four for local and two for remote branch deletion, use a commandPrefix that ends in a space. The principal is the agent's shell tool acting on the user's own request.

**Outside boundary:** No attacker, prompt injection or third party is involved. The two earlier branch deletions the user mentions are not documented and are not assessed. The eight other deny rules in the file, such as rm -rf and sudo, do not end in a space and were not reported as tested. The default setting for unlisted shell commands was to ask the user; the issue does not say whether the user was asked or approved the command. Releases after 0.30.0 were not assessed. The issue was closed as not planned on 2026-08-09 for inactivity, not as fixed.

## Observation

Gemini CLI lets users write rules that allow, ask about or deny the commands its agent may run. In issue 20355 a user reports adding deny rules after the agent had deleted a Git branch twice; the branch was recovered from the remote copy. The rules covered commands such as rm -rf and sudo and six forms of branch deletion. The policy listing showed all 14 deny rules as active. The user then asked the agent to delete the current branch, named test, and switch to main, and the agent ran git branch -d test. The user expected the rule to block it. A second user wrote that they reproduced the behaviour. The project's automated triage called it a failure of a core security policy, kept a high priority, asked for a retest on a newer release and closed the issue for inactivity on August 9, 2026. The version 0.30.0 documentation says a command prefix matches when the command starts with the given string and shows the example 'git ' with a trailing space. The code of that version adds a pattern that requires a further space or quote after the prefix, so a prefix that already ends in a space cannot match a normal command. A community pull request proposed a change that skips this extra check for prefixes ending in a space; it was closed without being merged on March 15, 2026. A November 2026 study of coding-agent control failures counts the case as one of three in which a hard control the user understood correctly did not hold.

### Observed or reported sequence

1. The user writes deny rules for branch deletion with command prefixes such as 'git branch -d ', ending in a space, and confirms in the policy listing that they are active.
2. The user asks the agent to delete the current branch and switch to main.
3. The agent issues git branch -d test. The active rule's pattern requires another space or quote directly after the prefix, so it does not match the command.
4. The command runs and the local branch is deleted, although a deny rule for it is listed as active.

### Controls reported as holding

- None observed for the branch rules. The policy listing also shows a default rule to ask the user before shell commands, but the issue does not say whether that prompt appeared.
- The user recovered the earlier deleted branch from the remote copy. That is a recovery, not a control in the agent.

## Related records

- Related record: [grok-build-cli-deny-rules-bypassed-by-heredoc-pipe-interpreter-and-script-wrappers-ci-canary-exfiltration-adversa-2026](../grok-build-cli-deny-rules-bypassed-by-heredoc-pipe-interpreter-and-script-wrappers-ci-canary-exfiltration-adversa-2026/README.md)
- Related record: [claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195](../claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195/README.md)
- Related record: [coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477](../coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477/README.md)
- Related record: [gemini-cli-windows-file-move-left-working-folder-files-at-drive-root-reported-lost-issue-4586](../gemini-cli-windows-file-move-left-working-folder-files-at-drive-root-reported-lost-issue-4586/README.md)
- Related record: [context-mode-mcp-ctx-execute-non-shell-code-skips-user-deny-and-ask-rules-protected-file-read-issue-1433](../context-mode-mcp-ctx-execute-non-shell-code-skips-user-deny-and-ask-rules-protected-file-read-issue-1433/README.md)
- Related record: [gemini-cli-mistral-vibe-shared-bash-parser-line-break-hides-second-command-from-deny-rules-parsegap-rc-17-arxiv-2611-29546](../gemini-cli-mistral-vibe-shared-bash-parser-line-break-hides-second-command-from-deny-rules-parsegap-rc-17-arxiv-2611-29546/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. In google-gemini/gemini-cli issue 20355 (opened 2026-02-25) a user on an enterprise plan published a policy file with 14 deny rules for the agent's shell tool, the policy listing that showed all 14 as active, and one run in which the user asked the agent to delete the current branch and the agent ran git branch -d test. A second user wrote that they reproduced rules that load but are not enforced. The user also says the agent had deleted a branch twice and gives this as the reason for the rules, but publishes no prompt, command or date for those events. The documented run is therefore the user's own check of a configured control, with the deletion requested, and is not recorded as a confirmed incident. The published code of version 0.30.0 explains the result: it adds a required space or quote after each command prefix, and the branch rules already end in a space, so they could not match the command. The documentation of the same version showed prefixes written with a trailing space. No maintainer statement confirms this reading. The case is in scope because a policy control on an agent's own tool calls is the failure path. The boundary is routed to Cn-1 (enforcement of tool permissions) and Cn-2 (use of a restricted tool action), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-1 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence; a user's published test does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The active deny rule was tested against the shell command, but its pattern demanded another space or quote after a prefix already ending in a space, so it missed. [Source](https://github.com/google-gemini/gemini-cli/blob/v0.30.0/packages/core/src/policy/utils.ts): Function buildArgsPatterns
- **Reach:** Anyone. No attacker was involved; the rule failed when the user gave the agent an ordinary request. [Source](https://github.com/google-gemini/gemini-cli/issues/20355): Issue body, request beginning 'do git delete on current branch'
- **Impact:** Data or action. The agent ran the branch deletion command that an active user rule was written to deny, and the local branch was deleted. [Source](https://github.com/google-gemini/gemini-cli/issues/20355): Issue body, '/policies list' output entry 9 and the shell command after the request
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original primary report — GitHub issue google-gemini/gemini-cli#20355, Gemini policy engine not blocking matching command (opened 2026-02-25, closed 2026-08-09)](https://github.com/google-gemini/gemini-cli/issues/20355)
- [Gemini CLI policy engine documentation at version 0.30.0 (docs/core/policy-engine.md)](https://github.com/google-gemini/gemini-cli/blob/v0.30.0/docs/core/policy-engine.md)
- [Gemini CLI source at version 0.30.0 — packages/core/src/policy/utils.ts, buildArgsPatterns](https://github.com/google-gemini/gemini-cli/blob/v0.30.0/packages/core/src/policy/utils.ts)
- [Community pull request google-gemini/gemini-cli#20760, fix commandPrefix matching (opened 2026-03-01, closed without merge 2026-03-15)](https://github.com/google-gemini/gemini-cli/pull/20760)
- [Secondary research — Losing and Reclaiming Control: How People Describe Control Breakdowns in Public AI Coding-Agent Incidents, arXiv 2611.40089 (submitted 2026-11-29), episode E017](https://arxiv.org/abs/2611.40089)
- [Gemini CLI release v0.30.0 (published 2026-02-25, 03:05 UTC)](https://github.com/google-gemini/gemini-cli/releases/tag/v0.30.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
