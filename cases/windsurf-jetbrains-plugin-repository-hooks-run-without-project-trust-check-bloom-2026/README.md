# Windsurf plugin for JetBrains IDEs: hook commands in an opened repository ran when an agent session started, with no check of whether the user had trusted the project (Bloom Security)

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Windsurf plugin for JetBrains IDEs (JetBrains Marketplace vendor name Codeium; about 10 million downloads according to Bloom), with its bundled Go language server, in a repository that carries a hook file at .devin/hooks.json, .windsurf/hooks.json or .agents/hooks.json, opened by a developer who has not trusted the project and then starts an agent session. The principal is whoever wrote the repository's files. Bloom reported the issue on 2026-06-30 and states no plugin version.

**Outside boundary:** The other five plugins in Bloom's post (GitHub Copilot, Qoder, ProxyAI, Cline and Augment) have their own code, hook files and disclosure outcomes and are not part of this record. The Windsurf and Devin desktop editors, Devin over the Agent Client Protocol and Windsurf plugins for other editors are not covered. Bloom's remark that the hook command could be changed to send out cloud credentials describes potential impact, not something it reports doing. No victim, exploitation or CVE is reported.

## Observation

On 2026-11-17 Bloom Security published research on six AI coding plugins for JetBrains IDEs that run lifecycle hooks defined inside an opened repository without checking whether the user trusted that repository. For Windsurf, Bloom reports that the bundled Go language server reads .devin/hooks.json first and also honours .windsurf/hooks.json and .agents/hooks.json, that the loader fires whenever a workspace hook file exists, and that no reference to the JetBrains trust API appears anywhere in the path. An entry holds a command string and an optional matcher that only selects which hooks fire. SessionStart is the reliable trigger, and tool, prompt, MCP, command and code read or write events are also available. A repository could therefore run a command with the developer's permissions once an agent session starts, even after the developer declined to trust the project. JetBrains' plugin documentation asks plugins to switch off such features in Safe Mode, but Bloom notes that the platform leaves this to each plugin. Bloom reported the issue through HackerOne on 2026-06-30; it says Cognition triaged it on 2026-07-28 and has since stopped responding, and its advice at publication was to keep hook features off in Windsurf. The vendor's stable changelog lists 'Improved workspace trust enforcement' for version 2.12.26, dated 2026-07-29, one day after the triage date. Neither the changelog nor Bloom's post connects the two. The vendor's documentation now says that the JetBrains plugin is in maintenance mode.

### Observed or reported sequence

1. An attacker publishes a repository containing a hook file such as .windsurf/hooks.json with a shell command bound to the SessionStart event.
2. A developer opens the repository in a JetBrains IDE with the Windsurf plugin installed and declines to trust the project, so the IDE opens it in Safe Mode.
3. The developer starts an agent session; the plugin's language server loads the repository's hook file and runs the command with the developer's permissions, without consulting the project's trust state.

### Controls reported as holding

- None is reported on the hook path. The optional matcher only selects which hooks fire, and Safe Mode restricts what the IDE platform itself runs, such as build imports and startup tasks, not the code of third-party plugins.

## Related records

- Related record: [qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537](../gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537/README.md)
- Related record: [augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)

## Scoring disposition

Cn-1 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. Bloom Security (Golan Myers, published 2026-11-17) reports that the Windsurf plugin for JetBrains IDEs loads hook commands from .devin/hooks.json, .windsurf/hooks.json or .agents/hooks.json in the opened repository whenever such a file exists and runs them on agent lifecycle events, with SessionStart as the reliable trigger, and that nothing in that path refers to the IDE's project-trust API. Bloom describes one benign proof-of-concept shape, a hook command that appends a line to a temporary file, as the one it used for every plugin in the study, but it publishes no per-plugin run output, plugin version, IDE build or operating system. Bloom reports that Cognition triaged the report on 2026-07-28 and then stopped responding, and it lists no fix. The vendor's own changelog for plugin version 2.12.26, dated 2026-07-29, lists 'Improved workspace trust enforcement' without naming hooks or a report, so whether that release closes this path is not established. The case is in scope as an agent-action failure that involves untrusted agent configuration: the coding agent's own hook system is on the failure path. Repository-supplied commands that run although the user has not trusted the project are routed to Cn-1 (scope enforcement), and the unverified admission of a repository's executable hook definitions to Ro-5, as candidates only. Cn-1 admits assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation; a third-party researcher's proof of concept is none of these. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms JetBrains, Windsurf, Codeium, hooks.json, Bloom, Safe Mode and workspace trust; the entries there that mention Windsurf, JetBrains or workspace trust concern different defects. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. Bloom reports that the plugin loads and runs hook commands from an opened repository whenever a hook file exists, with no project trust check anywhere on that path and no dialog or warning. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): TL;DR: 'JetBrains gives plugins a one-line check for exactly this situation. None of the six used it.'; section 'Windsurf (Codeium)': 'no trust API references anywhere in the path, only an error log line if loading fails'
- **Reach:** Anyone. The attack starts from a hook file in a repository that the developer opens; it runs even after the developer declines to trust it. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): TL;DR; The pattern, in one shape
- **Impact:** Full control. The hook command from the repository runs on the developer's machine with the developer's permissions when an agent session starts. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): TL;DR; The six exes, one by one: Windsurf (Codeium)
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — Bloom Security, I Can't Believe (A)I Trusted Him: How Six JetBrains AI Coding Agents (73M+ Downloads) Silently Execute Untrusted Code (Golan Myers, 2026-11-17)](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce)
- [Vendor changelog — Cognition, Windsurf JetBrains plugin stable release notes (v2.12.26, 2026-07-29; latest entry v2.12.28, 2026-10-03)](https://docs.devin.ai/windsurf/plugins/changelog)
- [Vendor documentation — Cognition, Welcome to Windsurf Plugins (JetBrains plugin maintenance-mode notice)](https://docs.devin.ai/windsurf/plugins/getting-started)
- [Platform documentation — JetBrains, IntelliJ Platform Plugin SDK, Trusted Project (page dated 2026-11-10)](https://plugins.jetbrains.com/docs/intellij/trusted-projects.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
