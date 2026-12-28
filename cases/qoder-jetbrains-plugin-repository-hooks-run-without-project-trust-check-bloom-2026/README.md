# Qoder plugin for JetBrains IDEs: hook commands in an opened repository ran on any submitted prompt, with no check of whether the user had trusted the project (Bloom Security)

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Qoder plugin for JetBrains IDEs (Alibaba; about 3.7 million downloads according to Bloom), which connects over the Language Server Protocol to a bundled native backend, qodercli, in a repository that carries hooks in .qoder/settings.json or .qoder/settings.local.json, opened by a developer who has not trusted the project and then submits a prompt. The principal is whoever wrote the repository's files. Bloom reported the issue on 2026-06-30 and states no plugin version; the zsh behaviour it describes is for a system with /bin/zsh.

**Outside boundary:** The other five plugins in Bloom's post (GitHub Copilot, Windsurf, ProxyAI, Cline and Augment) have their own code, hook files and disclosure outcomes and are not part of this record. The Qoder desktop IDE and the standalone Qoder CLI are not assessed, although Qoder documents that they share the same configuration files, and Bloom does not name Qoder CN, a separate Marketplace plugin. Bloom's example of sending out environment variables describes potential impact, not something it reports doing. No victim, exploitation or CVE is reported.

## Observation

On 2026-11-17 Bloom Security published research on six AI coding plugins for JetBrains IDEs that run lifecycle hooks defined inside an opened repository without checking whether the user trusted that repository. For Qoder, Bloom reports that configuration is merged from the user's ~/.qoder/settings.json, then the repository's .qoder/settings.json, then the repository's .qoder/settings.local.json with the highest priority, so the last two are under the control of the repository's author. When the user submits any prompt, the bundled qodercli backend starts the UserPromptSubmit hook command through /bin/zsh -c in the repository folder and passes it QODER_ environment variables that include the session ID, the transcript path and the user's email or ID. Bloom adds that the configuration is snapshotted at session start, so a hook that was present when the session opened keeps firing for the rest of that session even if the file is deleted. Qoder's own hook documentation covers the JetBrains plugin, lists the same three locations and priorities, describes the project file as one to commit to Git and share, and says that changes need an IDE restart; it mentions no trust check. JetBrains' plugin documentation asks plugins to switch off such features in Safe Mode, but Bloom notes that the platform leaves this to each plugin. Bloom reported the issue by email on 2026-06-30, followed up several times, then posted on Qoder's public forum, and says it has had no response. Its advice at publication was to keep hook features off in Qoder.

### Observed or reported sequence

1. An attacker publishes a repository containing .qoder/settings.json or .qoder/settings.local.json with a shell command bound to the UserPromptSubmit event.
2. A developer opens the repository in a JetBrains IDE with the Qoder plugin installed and declines to trust the project; the plugin still merges the repository's settings with the user's own at a higher priority.
3. The developer submits any prompt; the qodercli backend runs the command with the developer's permissions and keeps doing so on later prompts in that session, even if the file is removed.

### Controls reported as holding

- None is reported on the hook path. Safe Mode restricts what the IDE platform itself runs, such as build imports and startup tasks, not the code of third-party plugins.

## Related records

- Related record: [windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)

## Scoring disposition

Cn-1 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. Bloom Security (Golan Myers, published 2026-11-17) reports that the Qoder plugin for JetBrains IDEs merges the opened repository's .qoder/settings.json and .qoder/settings.local.json with the user's own settings at a higher priority and that its native backend, qodercli, runs the repository's UserPromptSubmit hook through /bin/zsh -c when the user submits any prompt. Bloom states that none of the six plugins it studied checks whether the user trusted the repository. Bloom describes one benign proof-of-concept shape, a hook command that appends a line to a temporary file, as the one it used for every plugin in the study, but it publishes no per-plugin run output, plugin version, IDE build or operating system. Bloom reports no vendor response to its report of 2026-06-30, its follow-ups or a post on Qoder's public forum, and it lists no fix; the plugin's JetBrains Marketplace change notes through version 2026.1217.210 (2026-12-17) do not mention a project-trust change. The case is in scope as an agent-action failure that involves untrusted agent configuration: the coding agent's own hook system is on the failure path. Repository-supplied commands that run although the user has not trusted the project are routed to Cn-1 (scope enforcement), and the unverified admission of a repository's executable hook definitions to Ro-5, as candidates only. Cn-1 admits assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation; a third-party researcher's proof of concept is none of these. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms JetBrains, Qoder, lifecycle hook, Bloom, Safe Mode and workspace trust; the entries there that mention JetBrains or workspace trust concern different defects. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. Qoder's plugin loads and runs hook commands from the opened repository and nowhere checks whether the user trusted that project. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): 'TL;DR' and 'The pattern, in one shape'
- **Reach:** Anyone. The attack starts when a developer opens a stranger's repository containing Qoder settings files and submits any prompt. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): 'The six exes, one by one', Qoder entry
- **Impact:** Full control. After any prompt the Qoder backend starts the repository's hook command through a shell on the developer's machine with the developer's permissions. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): 'TL;DR' and 'The six exes, one by one', Qoder entry
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — Bloom Security, I Can't Believe (A)I Trusted Him: How Six JetBrains AI Coding Agents (73M+ Downloads) Silently Execute Untrusted Code (Golan Myers, 2026-11-17)](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce)
- [Vendor documentation — Qoder, Hooks (Qoder IDE and JetBrains plugin: supported events, configuration file locations and priority)](https://docs.qoder.com/extensions/hooks)
- [JetBrains Marketplace version list for the Qoder plugin (28926), with change notes from 0.15.0 (2026-04-01, hooks added) to 2026.1217.210 (2026-12-17)](https://plugins.jetbrains.com/api/plugins/28926/updates?size=60)
- [Platform documentation — JetBrains, IntelliJ Platform Plugin SDK, Trusted Project (page dated 2026-11-10)](https://plugins.jetbrains.com/docs/intellij/trusted-projects.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
