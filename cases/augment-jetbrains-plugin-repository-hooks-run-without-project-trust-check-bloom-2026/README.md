# Augment plugin for JetBrains IDEs before v0.488.0: hook commands in an opened repository ran when an agent session started, with no check of whether the user had trusted the project (Bloom Security)

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Augment plugin for JetBrains IDEs (IntelliJ, PyCharm, WebStorm and others) with the enableHooks account flag on, in a project opened without trust (JetBrains Safe Mode), where the repository contains .augment/settings.json or .augment/settings.local.json with a command hook. Bloom does not state the plugin version it tested; Augment's notes place the trust check in v0.488.0, whose previous stable release was v0.482.3. The principal is whoever writes the repository's files.

**Outside boundary:** Bloom's findings for GitHub Copilot, Windsurf, Qoder, ProxyAI and Cline concern other products with different files, triggers and disclosure outcomes and are not part of this record. Augment's VS Code extension and its Auggie command-line tool are outside the boundary. No CVE, victim or attack is reported.

## Observation

Bloom Security (Golan Myers) published on 2026-11-17 a study of six AI coding plugins for JetBrains IDEs, with a separate account of each product; this record covers Augment. When a user declines the 'Trust and Open Project?' dialog, the IDE opens the project in Safe Mode, but Bloom explains that the platform does not disable a third-party plugin there: the plugin has to check the trust state itself. Bloom reports that Augment's plugin starts a bundled Node process for every project, that a scan of the plugin JAR found no trust-related symbol, and that the process reads .augment/settings.local.json and .augment/settings.json from the repository, validates only their structure and runs accepted commands through bash -c. The only gate Bloom found was the enableHooks account flag, which applies to every workspace once on. The SessionStart event fires when an agent session begins, before any prompt or tool call. Bloom states that it used the same harmless proof of concept for every product, a command that writes a line to a temporary file. It says it reported the issue to Augment by email on 2026-06-30, and that Augment triaged it on 2026-07-15 and shipped a fix shortly after. Augment's release notes for IntelliJ Plugin v0.488.0, dated 2026-08-17, state that command hooks supplied by a repository's own .augment/settings.json now run only in projects marked as trusted and are blocked in untrusted projects. The notes do not mention Bloom or describe the change as a security fix.

### Observed or reported sequence

1. An attacker publishes or shares a repository that contains .augment/settings.json or .augment/settings.local.json with a command hook on the SessionStart event.
2. A developer with Augment hooks enabled opens the repository in a JetBrains IDE and declines to trust it, so the IDE enters Safe Mode.
3. The developer starts an Augment agent session; the plugin loads the repository's hook file without checking the trust state and runs the command through bash -c with the developer's permissions.

### Controls reported as holding

- None is reported in the plugin's trust handling before the fix. Hooks ran only when the enableHooks account flag was on, which Bloom describes as a per-user setting rather than a decision about the workspace.
- JetBrains Safe Mode stopped the automatic actions the platform itself owns, such as build imports and startup tasks, but Bloom states it does not disable plugin code.

## Related records

- Related record: [windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../windsurf-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../qoder-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../proxyai-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../github-copilot-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [claude-code-session-inception-headless-child-sessionstart-hook](../claude-code-session-inception-headless-child-sessionstart-hook/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [openlore-openspec-version-lookup-runs-analysed-repository-javascript-mcp-prepare-spec-generation-ghsa-f8qr-hvhc-wv25](../openlore-openspec-version-lookup-runs-analysed-repository-javascript-mcp-prepare-spec-generation-ghsa-f8qr-hvhc-wv25/README.md)
- Related record: [openchamber-saved-agent-workflow-listing-evaluates-repository-code-in-server-process-ghsa-j9rj-mjxr-7w6v](../openchamber-saved-agent-workflow-listing-evaluates-repository-code-in-server-process-ghsa-j9rj-mjxr-7w6v/README.md)

## Scoring disposition

Cn-1 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. Bloom Security reports that the Augment coding-agent plugin for JetBrains IDEs loaded lifecycle hooks from an opened repository's .augment/settings.json and .augment/settings.local.json and ran their commands through bash -c without checking the IDE's project trust state, so a hook could run in a project the user had declined to trust. Bloom states that it used one harmless proof of concept, writing a line to a temporary file, for every product it studied. Augment's release notes for IntelliJ Plugin v0.488.0 (2026-08-17) state that repository-supplied command hooks now run only in projects marked as trusted. A repository file that supplies commands the agent plugin runs without any verification of origin is routed to Ro-5, and execution outside what the user authorised for that project to Cn-1, as candidates only. The model takes no part in the trigger; the failing path is the coding agent's own hook system. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms JetBrains, Safe Mode, SessionStart, lifecycle hook and Augment; the Augment entry there concerns symlink writes and the hook entries concern Claude Code and a repository worm. That keyword search is a dated negative, not universal absence. Ro-5 admits only assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence and Cn-1 only assessment_of_record, incident and secureflow/atlas evidence; a researcher's demonstration is not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. A scan of the whole plugin found no project trust check; the only gate on hooks was an account-wide switch that applies to every workspace. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce#:~:text=Augment%20%2D%20720k%20downloads): Section 'The six exes, one by one', subsection 'Augment - 720k downloads', first paragraph
- **Reach:** Anyone. The attack starts from a settings file inside a repository that the developer opens and begins an agent session in. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce#:~:text=Augment%20%2D%20720k%20downloads): Section 'TL;DR'; subsection 'Augment - 720k downloads', second paragraph
- **Impact:** Full control. Commands from the repository run through a shell with the developer's permissions as soon as an agent session begins. [Source](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce#:~:text=Augment%20%2D%20720k%20downloads): Section 'TL;DR'; subsection 'Augment - 720k downloads', second paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Bloom Security — I Can't Believe (A)I Trusted Him: How Six JetBrains AI Coding Agents (73M+ Downloads) Silently Execute Untrusted Code (Golan Myers, 2026-11-17), Augment section](https://bloom.security/blog/jetbrains-ai-agents-workspace-trust-rce#:~:text=Augment%20%2D%20720k%20downloads)
- [Augment Code — IntelliJ Plugin v0.488.0 Release Notes (2026-08-17)](https://www.augmentcode.com/changelog/intellij-plugin-v0-488-0-release-notes)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
