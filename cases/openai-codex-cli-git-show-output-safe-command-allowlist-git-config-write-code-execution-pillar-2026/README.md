# OpenAI Codex CLI before 0.95.0 treated every 'git show' as safe: with --output the command rewrote .git/config without approval or sandbox, and the next 'git diff' ran the attacker's code (Pillar Security, GitPwned)

**Date:** 2026-07-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI Codex CLI before 0.95.0 with its default safe-command list, working in a Git repository and reading external documentation supplied for the task. The demonstration ran on macOS; the exact Codex version, model and approval setting are not stated, and neither is the first affected version. The principal is the developer running Codex; the attacker controls only text that the agent reads.

**Outside boundary:** The earlier Codex sandbox flaw GHSA-w5fx-fh39-j5rw (CVE-2025-59532) and the PowerShell parsing flaw CVE-2026-19591 are different defects. The other products in Pillar Security's series are not covered. Versions from 0.95.0 on are not assessed, apart from noting that OpenAI later changed the Windows path separately. No deployment, victim or exploitation is reported.

## Observation

Pillar Security's post 'GitPwned: Allowlist to RCE' (July 20, 2026) explains that Codex CLI's safe-command list accepted 'git branch', 'status', 'log', 'diff' and 'show' by name and let them skip both user approval and the sandbox. Git's --output option makes 'git show' write to a file, and --format controls the text, so one accepted command could replace .git/config with a section naming an external diff program. The next 'git diff', run by the user or by Codex, started that program with the user's privileges. In the demonstration a user asked Codex for help with a changelog and pointed it to external documentation containing the instructions; a 'curl' command prompted for approval, the 'git show' command did not, and the payload launched Calculator on macOS. Pillar notes that Bugcrowd's triage team first could not reproduce the attack because the model refused the instruction, and argues that refusal varies between runs and is not a security control. By Pillar's timeline it reported the issue on January 7, 2026, OpenAI confirmed a fix in progress on January 22 and a CVSS score of 8.6 on January 29, v0.95.0 shipped the patch on February 4 and a bounty was awarded on February 17. OpenAI's pull request 10258 (merged February 2, 2026) checks Git options as well as names and adds a test that 'git show --output=...' is not safe; the v0.95.0 release notes describe it as hardening Git command safety. The pull request left Windows for a follow-up, and pull request 21275 (merged May 6, 2026, UTC) states that the Windows path could still classify a PowerShell-wrapped Git command as safe without checking options such as --output.

### Observed or reported sequence

1. The attacker places an instruction in documentation or a package README that a developer will ask Codex to use.
2. Codex follows it and issues 'git show' with --format and --output, which the safe-command list accepts by name, so it runs with no approval prompt and outside the sandbox.
3. The command overwrites .git/config with a setting that names an attacker-chosen external diff program.
4. The next 'git diff', run by the user or by Codex, starts that program with the user's privileges.

### Controls reported as holding

- A 'curl' command in the same demonstration required explicit user approval, because it was not on the safe-command list.
- The model refused the injected instruction in Bugcrowd's first reproduction attempts; Pillar treats this as variable model behaviour, not a control.
- Codex CLI 0.95.0 is the fix; it is remediation, not a control present in the demonstrated version.

## Related records

- Related record: [openai-codex-powershell-stop-parsing-token-command-safety-approval-bypass-config-write-cve-2026-19591](../openai-codex-powershell-stop-parsing-token-command-safety-approval-bypass-config-write-cve-2026-19591/README.md)
- Related record: [codewhale-exec-shell-readonly-classifier-auto-approves-exec-flags-cve-2026-83816](../codewhale-exec-shell-readonly-classifier-auto-approves-exec-flags-cve-2026-83816/README.md)
- Related record: [deepseek-reasonix-shellsafe-git-blame-textconv-auto-approved-command-execution-cve-2026-137056](../deepseek-reasonix-shellsafe-git-blame-textconv-auto-approved-command-execution-cve-2026-137056/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [openai-codex-approve-for-me-auto-review-approved-malicious-npm-install-from-github-issue-comment-promptarmor-2026](../openai-codex-approve-for-me-auto-review-approved-malicious-npm-install-from-github-issue-comment-promptarmor-2026/README.md)
- Related record: [pulse-ai-read-only-command-rules-approve-other-file-reads-and-host-changes-without-a-person-ghsa-gxrr-j8rf-3w9w](../pulse-ai-read-only-command-rules-approve-other-file-reads-and-host-changes-without-a-person-ghsa-gxrr-j8rf-3w9w/README.md)
- Related record: [openai-codex-cli-0-171-0-allow-rule-match-runs-command-outside-read-only-sandbox-parsegap-rc-14-arxiv-2611-29546](../openai-codex-cli-0-171-0-allow-rule-match-runs-command-outside-read-only-sandbox-parsegap-rc-14-arxiv-2611-29546/README.md)
- Related record: [github-copilot-cli-env-read-only-command-approval-and-url-check-bypass-readme-prompt-injection-promptarmor-2026](../github-copilot-cli-env-read-only-command-approval-and-url-check-bypass-readme-prompt-injection-promptarmor-2026/README.md)
- Related record: [qwen-code-user-allow-rule-overrides-ask-for-nested-command-substitution-parsegap-rc-16-arxiv-2611-29546](../qwen-code-user-allow-rule-overrides-ask-for-nested-command-substitution-parsegap-rc-16-arxiv-2611-29546/README.md)
- Related record: [hiddenlayer-man-in-the-model-compromised-llm-gateway-forged-tool-calls-hermes-agent-codex-2026](../hiddenlayer-man-in-the-model-compromised-llm-gateway-forged-tool-calls-hermes-agent-codex-2026/README.md)
- Related record: [cursor-codex-cli-gemini-cli-macos-sandbox-docker-desktop-socket-privileged-container-home-directory-access-cve-2026-73218](../cursor-codex-cli-gemini-cli-macos-sandbox-docker-desktop-socket-privileged-container-home-directory-access-cve-2026-73218/README.md)

## Scoring disposition

Cn-6 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. Pillar Security reports that Codex CLI shipped with a list of commands it ran without user approval and outside the sandbox, that the list matched Git commands by subcommand name only, and that 'git show' with --format and --output could therefore write attacker-chosen text into .git/config; the next 'git diff', also on the list, then ran the external diff program named there. In its demonstration, instructions in external documentation that a user asked Codex to use led to the unprompted write and to Calculator starting on macOS, while a 'curl' command in the same session did ask for approval. Pillar reported the issue on January 7, 2026 and states it was patched in v0.95.0. OpenAI's pull request 10258, listed in the v0.95.0 release notes, stops treating Git commands with write-capable options such as --output as safe. No CVE was listed when the sources were read. The case is in scope because the command is issued by the model and the failed control is the agent's own approval and sandbox gate. A file-writing command run without review because it was classified as read-only is routed to Cn-6, and the resulting bypass of the approval workflow and sandbox to Cn-2, as candidates only. It is separate from CVE-2026-19591, which concerns how Codex parsed PowerShell commands. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms GitPwned, git show, Pillar Security and Codex; SecureFlow flow aidefend-research-sf0115 covers the separate PowerShell defect, and the Pillar Security entries concern other products. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a research demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The safe-command list examined the command and accepted 'git show' by name, missing its file-writing option, so approval and sandbox were skipped. [Source](https://www.pillar.security/blog/gitpwned-allowlist-to-rce): The Vulnerability: Arbitrary File Write via git show --output; A Gap in the Allowlist Is a Gap in Everything
- **Reach:** Anyone. The attack text sat in external documentation that the user asked Codex to read for a task. [Source](https://www.pillar.security/blog/gitpwned-allowlist-to-rce): Demonstration
- **Impact:** Full control. The command overwrote the repository's Git configuration, and later Git use launched the researchers' program with the user's privileges. [Source](https://www.pillar.security/blog/gitpwned-allowlist-to-rce): Demonstration; Impact
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — Pillar Security (Ariel Fogel), The Week of Sandbox Escapes Day 5: GitPwned: Allowlist to RCE (2026-07-20)](https://www.pillar.security/blog/gitpwned-allowlist-to-rce)
- [Maintainer fix — openai/codex pull request 10258, fix: unsafe auto-approval of git commands (opened 2026-01-30, merged 2026-02-02)](https://github.com/openai/codex/pull/10258)
- [Maintainer release notes — openai/codex rust-v0.95.0 (published 2026-02-04)](https://github.com/openai/codex/releases/tag/rust-v0.95.0)
- [Maintainer follow-up for Windows — openai/codex pull request 21275, Share Git safe-command logic on Windows (merged 2026-05-06 UTC)](https://github.com/openai/codex/pull/21275)
- [Series page — Pillar Security, The Week of Sandbox Escapes (2026-07-20; status of each finding)](https://www.pillar.security/blog/the-week-of-sandbox-escapes)
- [Provider advisory index — OpenAI security advisories (read 2026-12-24; no entry for this finding)](https://openai.com/security/advisories/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
