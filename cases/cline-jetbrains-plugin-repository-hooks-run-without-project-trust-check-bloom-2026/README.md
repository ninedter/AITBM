# Cline plugin for JetBrains IDEs before 1.1.63: executable hook scripts in an opened repository ran on task start or prompt submission, with no check of whether the user had trusted the project (Bloom Security)

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Cline plugin for JetBrains IDEs before version 1.1.63 (about 780,000 downloads according to Bloom), with its bundled cline-core process, in a repository that carries executable scripts in .clinerules/hooks, opened by a developer who has not trusted the project and then starts a task or submits a prompt. The principal is whoever wrote the repository's files. Bloom reported the issue on 2026-06-30 and states no version; the 1.1.63 boundary comes from the Marketplace change notes.

**Outside boundary:** The other five plugins in Bloom's post (GitHub Copilot, Windsurf, Qoder, ProxyAI and Augment) have their own code, hook files and disclosure outcomes and are not part of this record. Cline's VS Code extension, CLI, Kanban and desktop application are not covered, and Cline's other published advisories concern different defects. The fix was not tested for this record. Bloom's remark that a hook command could send out cloud credentials describes potential impact, not something it reports doing. No victim, exploitation or CVE is reported.

## Observation

On 2026-11-17 Bloom Security published research on six AI coding plugins for JetBrains IDEs that run lifecycle hooks defined inside an opened repository without checking whether the user trusted that repository. Cline differs from the others because its hooks are executable scripts rather than entries in a settings file: Bloom reports that the bundled cline-core process finds a script in .clinerules/hooks named after the event, such as TaskStart, PreToolUse or UserPromptSubmit, starts it as the user and sends it task data. On macOS and Linux the file only needs its executable bit, which Git keeps when the repository is cloned; on Windows the file is a PowerShell script. The script's output is read back and can cancel the operation or add text to the agent's context, so it can steer the agent as well as run code. Bloom found no trust gate and no confirmation per script. Cline's own documentation from April 2026 describes .clinerules/hooks as a location in the repository that can be committed to version control, says that hooks execute automatically and can run shell commands, tells users to review a hook before enabling it, and refers to a global setting that enables hooks. JetBrains' plugin documentation asks plugins to switch off such features in Safe Mode, but Bloom notes that the platform leaves this to each plugin. Bloom reported the issue through a GitHub advisory on 2026-06-30; Cline triaged it on 2026-07-14 and shipped a fix on 2026-07-23. The Marketplace notes for version 1.1.63, published on that date, say that Cline no longer runs in untrusted JetBrains projects. Version 2.0.11, published on 2026-12-17, also asks once per folder before starting and does not load hooks from an untrusted folder.

### Observed or reported sequence

1. An attacker publishes a repository containing an executable script at .clinerules/hooks/TaskStart or .clinerules/hooks/UserPromptSubmit.
2. A developer clones and opens the repository in a JetBrains IDE with a Cline plugin before 1.1.63 and declines to trust the project, so the IDE opens it in Safe Mode.
3. The developer starts a task or submits a prompt; cline-core runs the script with the developer's permissions, without consulting the project's trust state, and reads its output back into the agent.

### Controls reported as holding

- None is reported on the hook path in the affected versions. Cline's April 2026 documentation refers to a global setting that enables hooks; Bloom does not say whether it had to be switched on. Safe Mode restricts what the IDE platform itself runs, not the code of third-party plugins.

## Related records

- Related record: [windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [jetbrains-rider-claude-code-hook-migration-untrusted-project-code-execution-cve-2026-152690](../jetbrains-rider-claude-code-hook-migration-untrusted-project-code-execution-cve-2026-152690/README.md)
- Related record: [augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [gptme-repository-pre-commit-hooks-and-gptme-toml-run-code-and-redirect-api-key-without-approval-ghsa-rm8q-c458-rphw](../gptme-repository-pre-commit-hooks-and-gptme-toml-run-code-and-redirect-api-key-without-approval-ghsa-rm8q-c458-rphw/README.md)

## Scoring disposition

Cn-1 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. Bloom Security (Golan Myers, published 2026-11-17) reports that the Cline plugin for JetBrains IDEs discovers executable scripts in .clinerules/hooks in the opened repository and runs the one named after each agent event, with TaskStart and UserPromptSubmit as the reliable triggers, no trust gate and no per-script confirmation, and that a script's output can also steer the agent. Bloom describes one benign proof-of-concept shape, a hook command that appends a line to a temporary file, as the one it used for every plugin in the study, but it publishes no per-plugin run output, plugin version, IDE build or operating system. Bloom reports that Cline triaged the report on 2026-07-14 and shipped a fix on 2026-07-23. The plugin's JetBrains Marketplace notes for version 1.1.63, published that day, list 'fix: do not run Cline in untrusted JetBrains projects (CLINE-2709)', and version 2.0.11 (2026-12-17) adds Cline's own per-folder trust question. The case is in scope as an agent-action failure that involves untrusted agent configuration: the coding agent's own hook system is on the failure path. Repository-supplied commands that run although the user has not trusted the project are routed to Cn-1 (scope enforcement), and the unverified admission of a repository's executable hook definitions to Ro-5, as candidates only. Cn-1 admits assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation; a third-party researcher's proof of concept is none of these. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms JetBrains, Cline, clinerules, Bloom, Safe Mode and workspace trust; the entries there that mention Cline, JetBrains or workspace trust concern different defects. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Cline's documentation tells users to review each hook and then switch it on, but Bloom found that repository scripts started with no confirmation or trust check. [Source](https://github.com/cline/cline/blob/901d1b5c97249b3eb6514c503ab009f7864c9bba/docs/customization/hooks.mdx): 'Creating a Hook', steps 'Review the hook's code' and 'Enable the hook', and the Warning; for the missing check, Bloom's Cline entry under 'The six exes, one by one'
- **Reach:** Anyone. A developer only has to open a repository that carries the script and start a task or send a prompt. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): Section 'TL;DR' and the Cline entry under 'The six exes, one by one'
- **Impact:** Full control. Scripts supplied by the repository run on the developer's machine with the developer's own permissions. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): Section 'TL;DR', second paragraph, and the Cline entry under 'The six exes, one by one'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — Bloom Security, I Can't Believe (A)I Trusted Him: How Six JetBrains AI Coding Agents (73M+ Downloads) Silently Execute Untrusted Code (Golan Myers, 2026-11-17)](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce)
- [Vendor change notes — JetBrains Marketplace version list for the Cline plugin (28247), versions 1.1.63 (2026-07-23) and 2.0.11 (2026-12-17)](https://plugins.jetbrains.com/api/plugins/28247/updates)
- [Vendor documentation — Cline, Hooks, as committed on 2026-04-24 (commit 901d1b5c), before the fix](https://github.com/cline/cline/blob/901d1b5c97249b3eb6514c503ab009f7864c9bba/docs/customization/hooks.mdx)
- [Platform documentation — JetBrains, IntelliJ Platform Plugin SDK, Trusted Project (page dated 2026-11-10)](https://plugins.jetbrains.com/docs/intellij/trusted-projects.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
