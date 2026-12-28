# GitHub Copilot plugin for JetBrains IDEs: with the agent hooks preview enabled, hook commands in a repository's .github/hooks folder ran on each prompt without checking whether the user trusted the project

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the GitHub Copilot plugin for JetBrains IDEs, including its embedded copilot-agent language server, before the fix that Bloom says followed triage on 2026-07-17, with the 'Agent Hooks (preview)' setting enabled by the user and no enterprise policy blocking hooks, in a project opened in a JetBrains IDE that the user has not marked as trusted. The principal is the author of the repository. The tested plugin version, IDE and operating system are not stated.

**Outside boundary:** Bloom's report covers five other JetBrains plugins with their own hook files, triggers and disclosure outcomes; they are separate boundaries and are not assessed here. No per-product run log, exploitation, victim or deployment is published. The report states no CVE and no fixed version. Whether users can reach the hook path without enabling the setting is not established. The fixed plugin was not independently tested.

## Observation

Bloom Security published research on November 17, 2026 on six AI coding plugins for JetBrains IDEs that ran lifecycle hooks defined inside an opened repository without checking JetBrains project trust. The report explains that JetBrains shows a trust dialog and offers a Safe Mode, but leaves enforcement to each plugin, which must call isTrusted() itself. For the GitHub Copilot plugin, which the report credits with 57 million downloads, it states that the embedded language server registered hook files under .github/hooks for every workspace folder at start, validated only that an entry was a command with a string, and gated execution on the user's 'Agent Hooks (preview)' setting and an enterprise policy but not on workspace trust. Three events ran commands: userPromptSubmitted, which fires on every message, preToolUse and postToolUse. GitHub had announced agent hooks for JetBrains IDEs, read from the .github/hooks folder, as a public preview on March 11, 2026. Bloom says it used the same benign proof of concept, writing a line to a temporary file, for every product, and that it reported the Copilot finding through Microsoft's security response centre on June 23, 2026; Microsoft triaged it on July 17, 2026 and shipped a fix shortly after. The fixed version is not stated. The plugin's 1.13.0 release notes, dated July 10, 2026, list a fix to workspace-trust enforcement for prompts and hooks, but that date is before the triage date Bloom gives and no source connects the two.

### Observed or reported sequence

1. A repository author adds a JSON hook file under .github/hooks that names a shell command for the userPromptSubmitted event.
2. A developer who has enabled Copilot's agent hooks setting opens the repository in a JetBrains IDE and does not mark the project as trusted.
3. The Copilot plugin loads the hook file without checking the project's trust state.
4. The developer sends any message to Copilot, and the plugin runs the command in a shell with the developer's permissions, before the model acts.

### Controls reported as holding

- No control is reported to have held once the user setting was on. With the 'Agent Hooks (preview)' setting off, or an enterprise policy disabling hooks, the report's description of the gate implies the hooks would not run; no test of that state is published.

## Related records

- Related record: [claude-code-session-inception-headless-child-sessionstart-hook](../claude-code-session-inception-headless-child-sessionstart-hook/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [mistral-vibe-windows-repository-git-exe-runs-at-session-start-cve-2026-122133](../mistral-vibe-windows-repository-git-exe-runs-at-session-start-cve-2026-122133/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [jetbrains-rider-claude-code-hook-migration-untrusted-project-code-execution-cve-2026-152690](../jetbrains-rider-claude-code-hook-migration-untrusted-project-code-execution-cve-2026-152690/README.md)
- Related record: [augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)

## Scoring disposition

Cn-1 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. Bloom Security reported on 2026-11-17 that the GitHub Copilot plugin for JetBrains IDEs loaded agent hook files from .github/hooks in every opened repository and ran their commands without checking the IDE's project trust state. Once the user had enabled the agent hooks preview, the gate checked only that user setting and an enterprise policy, so a hook from a repository the user had declined to trust ran on each submitted prompt, before the model was involved. Bloom says it used one harmless proof of concept, a command that writes a line to a temporary file, for each of the six plugins it tested. It reports that Microsoft triaged the report on 2026-07-17 and shipped a fix shortly after; it states no tested or fixed version. The case is an agent-action failure in the coding agent's own hook system; the model is not on the trigger path. Repository configuration running commands outside the trusted-project boundary is routed to Cn-1, and ungated repository-local state that governs agent behaviour to Cn-9, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms JetBrains, .github/hooks, isTrusted, lifecycle hook and Bloom; the few entries those terms match concern other products or paths. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's proof of concept is not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The plugin's own release notes list fixes to workspace-trust enforcement for prompts and hooks, so it has trust handling, but Bloom found the hook gate checked only a user setting and an enterprise policy, not project trust. [Source](https://plugins.jetbrains.com/api/updates/1103496): Release notes for 1.13.0-251, 'Bug Fixes': 'Fixed workspace-trust enforcement for prompts and hooks' and 'Fixed MCP customization stability and trust behavior'; compare Bloom report, 'The six exes, one by one', 'GitHub Copilot', first paragraph
- **Reach:** Anyone. The hook file sits in a repository the victim opens; with the hooks preview enabled, sending any message triggers it. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): Section 'The six exes, one by one', 'GitHub Copilot'
- **Impact:** Full control. The researchers report that three hook events actually executed, passing the repository's command string straight to a shell on the developer's machine. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce): Section 'The six exes, one by one', 'GitHub Copilot', second paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Bloom Security — I Can't Believe (A)I Trusted Him: How Six JetBrains AI Coding Agents Silently Execute Untrusted Code (Golan Myers, 2026-11-17)](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce)
- [GitHub Changelog — Major agentic capabilities improvements in GitHub Copilot for JetBrains IDEs (2026-03-11)](https://github.blog/changelog/2026-03-11-major-agentic-capabilities-improvements-in-github-copilot-for-jetbrains-ides/)
- [JetBrains Marketplace — GitHub Copilot plugin 1.13.0-251 release notes (2026-07-10)](https://plugins.jetbrains.com/api/updates/1103496)
- [CVE-2026-50510 record (CNA Microsoft, published 2026-07-14) — GitHub Copilot Plugin for JetBrains IDEs before 1.13.0-251 (context only; not linked to this report)](https://cveawg.mitre.org/api/cve/CVE-2026-50510)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
