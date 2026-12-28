# ProxyAI plugin for JetBrains IDEs: hook commands in an opened repository ran inside the IDE process on agent tool events, with no check of whether the user had trusted the project (Bloom Security)

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the ProxyAI plugin for JetBrains IDEs (about one million downloads according to Bloom), whose agent mode runs inside the IDE process, in a repository that carries hooks in .proxyai/settings.json, opened by a developer who has not trusted the project and then uses the agent. The principal is whoever wrote the repository's files. Bloom reported the issue on 2026-06-30 and states no plugin version; the public source read for this record is version 3.8.2 (commit 1c7a8569, 2026-05-28).

**Outside boundary:** The other five plugins in Bloom's post (GitHub Copilot, Windsurf, Qoder, Cline and Augment) have their own code, hook files and disclosure outcomes and are not part of this record. ProxyAI's chat, completion and other non-agent features are not assessed. Bloom's general statement that a hook fires before the model does anything does not carry over to ProxyAI without qualification, because none of the nine events it lists for ProxyAI is a session-start or prompt-submit event. No victim, exploitation or CVE is reported.

## Observation

On 2026-11-17 Bloom Security published research on six AI coding plugins for JetBrains IDEs that it found running lifecycle hooks defined inside an opened repository without checking whether the user trusted that repository; it says three of them (Cline, GitHub Copilot and Augment) have since shipped a fix. For ProxyAI, Bloom reports that agent mode runs inside the IDE process, that hooks are read from the repository's .proxyai/settings.json as per-event lists of commands, and that they are started with the IntelliJ Platform's own process-launching class in the project root. It lists nine events covering tool use, subagents, shell execution, file reads and edits, and agent stop, and finds no trust-API call or confirmation in the hook path; the matcher field only filters which hooks fire. ProxyAI's documentation says that a saved settings file is picked up automatically, that hooks run from the project root and that the stop event runs when the agent finishes or errors. The project's public source for version 3.8.2 shows the same path: HookManager.kt reads the project's settings and runs each enabled hook whose matcher fits, and HookExecutionService.kt starts the command through sh -c or cmd.exe /c. A repository could therefore run a command with the developer's permissions once the agent uses a tool or finishes, even after the developer declined to trust the project. JetBrains' plugin documentation asks plugins to switch off such features in Safe Mode, but Bloom notes that the platform leaves this to each plugin. Bloom reported the issue by email on 2026-06-30, followed up several times and says it has had no response. Its advice at publication was to keep hook features off in ProxyAI.

### Observed or reported sequence

1. An attacker publishes a repository containing .proxyai/settings.json with a shell command bound to an agent event such as beforeToolUse or stop.
2. A developer opens the repository in a JetBrains IDE with the ProxyAI plugin installed and declines to trust the project, so the IDE opens it in Safe Mode.
3. The developer gives the agent a task; when the agent calls a tool or finishes, the plugin starts the repository's command from the IDE process with the developer's permissions, without consulting the project's trust state.

### Controls reported as holding

- None is reported on the hook path. ProxyAI's documentation says that hook runs appear in the tool output panel, which shows a run but does not prevent it, and Safe Mode restricts what the IDE platform itself runs, not the code of third-party plugins.

## Related records

- Related record: [windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)

## Scoring disposition

Cn-1 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. Bloom Security (Golan Myers, published 2026-11-17) reports that the ProxyAI plugin for JetBrains IDEs reads hook commands from .proxyai/settings.json in the opened repository and starts them from inside the IDE process on agent tool, shell, file, subagent and stop events, with no trust-API call and no confirmation anywhere in the hook path. The project's public source for version 3.8.2 is consistent with that account: the hook manager reads the project's settings and passes each matching command to a service that starts it through a shell in the project root, and neither file contains a trust check. Bloom describes one benign proof-of-concept shape, a hook command that appends a line to a temporary file, as the one it used for every plugin in the study, but it publishes no per-plugin run output, plugin version, IDE build or operating system. Bloom reports no response to its report of 2026-06-30 and lists no fix; the newest stable version on the JetBrains Marketplace when checked on 2026-12-24 was 3.8.2-261, dated 2026-05-27, which predates the report. The case is in scope as an agent-action failure that involves untrusted agent configuration: the coding agent's own hook system is on the failure path. Repository-supplied commands that run although the user has not trusted the project are routed to Cn-1 (scope enforcement), and the unverified admission of a repository's executable hook definitions to Ro-5, as candidates only. Cn-1 admits assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation; a third-party researcher's proof of concept is none of these. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms JetBrains, ProxyAI, lifecycle hook, Bloom, Safe Mode and workspace trust; the entries there that mention JetBrains or workspace trust concern different defects. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. The researchers found no project trust check and no confirmation step anywhere in the plugin's hook path; the matcher only selects which hooks fire. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): The six exes, one by one: ProxyAI
- **Reach:** Anyone. The hook commands come from a settings file inside a repository that the developer opens, even after declining to trust it. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): TL;DR; The six exes, one by one: ProxyAI
- **Impact:** Full control. Hook commands written by the repository's author run on the developer's machine with the developer's permissions, started by the IDE's own process launcher. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): TL;DR; The six exes, one by one: ProxyAI
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — Bloom Security, I Can't Believe (A)I Trusted Him: How Six JetBrains AI Coding Agents (73M+ Downloads) Silently Execute Untrusted Code (Golan Myers, 2026-11-17)](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce)
- [Project source — ProxyAI 3.8.2, HookManager.kt at commit 1c7a8569 (2026-05-28)](https://github.com/carlrobertoh/ProxyAI/blob/1c7a8569fe5e34bb64cbc10fa32e6918e8358d98/src/main/kotlin/ee/carlrobert/codegpt/settings/hooks/HookManager.kt)
- [Project source — ProxyAI 3.8.2, HookExecutionService.kt at commit 1c7a8569 (2026-05-28)](https://github.com/carlrobertoh/ProxyAI/blob/1c7a8569fe5e34bb64cbc10fa32e6918e8358d98/src/main/kotlin/ee/carlrobert/codegpt/settings/hooks/HookExecutionService.kt)
- [Project documentation — ProxyAI, Hooks](https://docs.tryproxy.io/agent/hooks)
- [JetBrains Marketplace version list for the ProxyAI plugin (21056); newest entry 3.8.2-261, 2026-05-27](https://plugins.jetbrains.com/api/plugins/21056/updates)
- [Platform documentation — JetBrains, IntelliJ Platform Plugin SDK, Trusted Project (page dated 2026-11-10)](https://plugins.jetbrains.com/docs/intellij/trusted-projects.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
