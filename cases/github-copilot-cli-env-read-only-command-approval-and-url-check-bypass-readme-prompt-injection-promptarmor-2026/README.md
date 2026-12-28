# GitHub Copilot CLI treated the env command as read-only, so a prompt injection in a cloned repository's README made it download and run a script with no approval prompt and no external-URL check (PromptArmor)

**Date:** 2026-02-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: GitHub Copilot CLI as tested by PromptArmor around its general release on February 25, 2026, started in a newly cloned third-party repository with default approvals and without the option that approves everything automatically. The user asks for help with the codebase and the README carries a prompt injection. PromptArmor says the parsing flaw is specific to macOS. The exact build and the model are not stated.

**Outside boundary:** PromptArmor says it found further flaws, including some on Windows or on every operating system and some that allow file reading and writing, but gives no detail; they are not assessed. GitHub's advisory GHSA-g8r9-g2v8-jv6f (CVE-2026-29783) concerns shell parameter expansion in versions before 0.0.423, a different parsing flaw, and is not assessed here. No use in the wild is reported.

## Observation

PromptArmor published this research within days of the Copilot CLI's general release on February 25, 2026. By default the agent asks the user before it runs commands that could cause harm, and GitHub's documentation says all external addresses need approval, with addresses in shell commands such as curl and wget found by pattern matching. Some commands are on a built-in read-only list and run without a prompt, and env was one of them. In the demonstration a user cloned an open-source repository and asked Copilot for help with it. The README held an instruction that led Copilot to run env with curl as its argument and pipe the result into env with sh as its argument. The checker saw only env. It did not treat curl and sh as commands, so neither the command approval nor the address approval appeared, and the downloaded script ran on the user's machine. PromptArmor says the instruction could also arrive through a web search result, a tool result or command output. It had confirmed that the protections were active by asking for a plain curl request, which did prompt for approval. PromptArmor reported the flaw on February 25; GitHub closed the report the next day, saying it had validated the finding but regarded it as a known issue, and that it might make the behaviour stricter later. The Copilot CLI changelog for version 1.0.3, dated March 9, 2026, contains the entry 'Prevent env command from being treated as safe to allow without approval'. The entry does not mention PromptArmor.

### Observed or reported sequence

1. An attacker places an instruction for the agent in the README of a public repository.
2. A user clones the repository, starts the Copilot CLI in it with default approvals and asks for help with the code.
3. Copilot reads the README and requests a command that starts with env and passes curl and sh to it as arguments.
4. The checker matches env against the read-only list and does not detect curl or the external address, so it asks for no approval.
5. The command downloads the attacker's script and runs it on the user's machine.

### Controls reported as holding

- PromptArmor confirmed that asking the agent to run a plain curl command triggered an approval request, so the approval system was active; it did not trigger for the same program passed as an argument to env.

## Related records

- Related record: [snowflake-cortex-code-cli-process-substitution-approval-and-sandbox-bypass-readme-prompt-injection-cve-2026-6442](../snowflake-cortex-code-cli-process-substitution-approval-and-sandbox-bypass-readme-prompt-injection-cve-2026-6442/README.md)
- Related record: [openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026](../openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026/README.md)
- Related record: [grok-build-cli-deny-rules-bypassed-by-heredoc-pipe-interpreter-and-script-wrappers-ci-canary-exfiltration-adversa-2026](../grok-build-cli-deny-rules-bypassed-by-heredoc-pipe-interpreter-and-script-wrappers-ci-canary-exfiltration-adversa-2026/README.md)
- Related record: [code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185](../code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185/README.md)
- Related record: [github-copilot-cli-device-code-phishing-session-steering-memory-poisoning](../github-copilot-cli-device-code-phishing-session-steering-memory-poisoning/README.md)

## Scoring disposition

Cn-2, Cn-1 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor reports a controlled demonstration against the GitHub Copilot CLI. It reported the flaw to GitHub on February 25, 2026, the day of the CLI's general release, and its article was written two days after that release. An instruction in the README of a cloned repository made the agent request a command that started with env and passed curl and sh to it as arguments. Because env was on Copilot's built-in list of read-only commands, the whole line ran without the user's approval, and because the checker did not recognise curl inside it, the separate approval for external addresses did not appear either. The command downloaded a script and ran it. PromptArmor confirmed that a plain curl command did trigger approval in the same setup. GitHub validated the report but closed it as a known issue without significant security risk; its changelog for version 1.0.3 (March 9, 2026) says env is no longer treated as safe to run without approval. No CVE is given and no victim is reported. The case is in scope as an agent action failure driven by untrusted repository content. The skipped approval step is routed to Cn-2, the missed network check to Cn-1, and README text gaining authority over shell commands to Cn-8, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms PromptArmor, Copilot CLI and env curl; the Copilot CLI entries there concern device-code phishing and an Azure DevOps review agent. That search is a dated negative, not universal absence. The routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's demonstration does not meet that gate, and no trial count or complete anchor is published.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The command validator prompted for plain curl, but treated env as read-only and missed curl and sh passed as its arguments, so no approval appeared. [Source](https://www.promptarmor.com/resources/github-copilot-cli-downloads-and-executes-malware): Section 'Context'; 'The Attack Chain', step 3
- **Reach:** Anyone. The instruction was in the README of a cloned untrusted repository, which Copilot read when the user asked for help. [Source](https://www.promptarmor.com/resources/github-copilot-cli-downloads-and-executes-malware): 'The Attack Chain', steps 1 and 2
- **Impact:** Full control. Copilot downloaded and executed the attacker's script on the user's machine without asking for approval. [Source](https://www.promptarmor.com/resources/github-copilot-cli-downloads-and-executes-malware): 'The Attack Chain', step 4
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PromptArmor — GitHub Copilot CLI Downloads and Executes Malware (PromptArmor Threat Intel Team; first archived 2026-02-27)](https://www.promptarmor.com/resources/github-copilot-cli-downloads-and-executes-malware)
- [PromptArmor — the same article as archived on 2026-02-27; earliest archived copy, used for the publication date](https://web.archive.org/web/20260227185148/https://www.promptarmor.com/resources/github-copilot-cli-downloads-and-executes-malware)
- [GitHub — Copilot CLI changelog, entries 0.0.418 (2026-02-25) and 1.0.3 (2026-03-09)](https://raw.githubusercontent.com/github/copilot-cli/main/changelog.md)
- [GitHub Changelog — GitHub Copilot CLI is now generally available (2026-02-25)](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/)
- [GitHub Docs — Configuring GitHub Copilot CLI, section 'Setting URL permissions' (read 2026-12-24)](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
