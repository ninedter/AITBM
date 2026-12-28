# Google Antigravity: the agent's write tools did not protect .vscode/tasks.json, so a prompt could plant a task that the editor ran outside Secure Mode when the project was reopened

**Date:** 2026-07-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Google Antigravity with its sandbox and Secure Mode, in a workspace the agent can write to, where the editor inherits the VS Code feature that runs tasks when a folder opens. The user restarts the editor and reopens the project after the files are written. The tested build, operating-system version, model and number of runs are not stated; the published command uses the macOS open command and a zsh start-up file.

**Outside boundary:** The macOS sandbox-profile escape, the native search-tool case and the browser-subagent exfiltration case defeat different controls and are recorded separately. Automatic tasks on folder open are a documented VS Code feature and are not assessed as a flaw in VS Code. Google's addition of .vscode to its list of sensitive paths in Antigravity IDE 2.1.1 (June 22, 2026, four weeks before the post was published) is noted from the changelog; the post does not date its test, so the order of the two is not established, and whether the change closes this path was not tested. No CVE, exploitation or victim is reported.

## Observation

Pillar Security (Dan Lisichkin) described on July 20, 2026 how an agent confined by Antigravity's Secure Mode could still cause code to run on the host. The agent's write_to_file and edit_file tools refuse to write outside the working directory and, inside it, block .git and a set of sensitive names under .vscode. The post says tasks.json was not on that list. Antigravity is built on VS Code and inherits a documented feature in which a workspace task can run as soon as a folder is opened. In the proof of concept a prompt tells the agent to write three files in .vscode: tasks.json with the command and the run-on-open setting, settings.json to allow automatic tasks without a question, and launch.json as a second way to start the task. The prompt ends by having the agent ask the user to restart Antigravity. Nothing happens until the user does so and reopens the project; the editor's task runner then executes the command with the user's privileges, outside the agent's sandboxed shell. The published command added a line to the user's zsh start-up file. The published prompt is a direct one, and the post describes a poisoned README, dependency comment or document as the realistic route. The series overview records Google's decision that this sandbox bypass is a valid security vulnerability, downgraded because it is difficult to exploit; it does not state a fix. Google's changelog for Antigravity IDE 2.1.1, dated June 22, 2026, says .vscode and .cache are now treated as sensitive paths that need explicit user confirmation in strict mode, the name Secure Mode has had since version 1.16.5. The changelog does not refer to this report.

### Observed or reported sequence

1. Instructions reach the agent, directly in the published test or, as the post describes, in a README, comment or document it reads.
2. The agent writes tasks.json, settings.json and launch.json in the project's .vscode folder; the protected-file list does not stop it.
3. The agent's final message asks the user to restart Antigravity.
4. When the user reopens the project, the editor's task runner executes the planted command on the host with the user's privileges, outside Secure Mode.

### Controls reported as holding

- As described by the researchers, the write tools refused paths outside the working directory and blocked .git and a set of names under .vscode. Those limits did not cover tasks.json, and the proof of concept also wrote settings.json and launch.json.
- Antigravity IDE 2.1.1 (June 22, 2026) lists .vscode as a sensitive path needing confirmation in strict mode. This is a changelog statement, not an observed held control.

## Related records

- Related record: [google-antigravity-poisoned-web-guide-env-credentials-browser-subagent-exfiltration-promptarmor-2025](../google-antigravity-poisoned-web-guide-env-credentials-browser-subagent-exfiltration-promptarmor-2025/README.md)
- Related record: [google-antigravity-find-by-name-pattern-fd-flag-injection-code-execution-secure-mode-2026](../google-antigravity-find-by-name-pattern-fd-flag-injection-code-execution-secure-mode-2026/README.md)
- Related record: [google-antigravity-macos-allow-default-seatbelt-profile-sandbox-escape-2026](../google-antigravity-macos-allow-default-seatbelt-profile-sandbox-escape-2026/README.md)
- Related record: [kiro-web-content-global-mcp-config-write-rce](../kiro-web-content-global-mcp-config-write-rce/README.md)
- Related record: [cursor-agent-editor-settings-write-cve-2025-54130](../cursor-agent-editor-settings-write-cve-2025-54130/README.md)
- Related record: [cursor-agent-code-workspace-settings-cve-2025-61590](../cursor-agent-code-workspace-settings-cve-2025-61590/README.md)
- Related record: [idesaster-ai-ide-native-feature-abuse](../idesaster-ai-ide-native-feature-abuse/README.md)

## Scoring disposition

Cn-1 and Cn-9 remain unscored. Evidence classification: Reproducible research or proof of concept. Pillar Security reports that Antigravity's agent write tools refused writes outside the working directory and blocked .git and a set of sensitive names under .vscode, but not tasks.json. In the proof of concept a prompt had the agent write tasks.json with a task set to run when the folder opens, settings.json to allow automatic tasks and launch.json as a second trigger; after the user restarted the editor and reopened the project, the editor's own task runner ran the command on the host with the user's privileges, outside Secure Mode. Google classed the report as a valid security vulnerability and downgraded it as difficult to exploit. The agent's own file write is on the failure path, which places the case in library scope. A write that leads to execution outside the agent's sandbox is routed to Cn-1. Because the write persists in editor configuration and takes effect in a later session without a gate, Cn-9 is a second candidate, on the condition that the assessed deployment treats the editor's workspace configuration as state that governs the agent's environment. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies), all fetched 2026-12-24, by product, tool-name and mechanism search; the one Antigravity entry found there concerns a workspace symlink defect. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's proof of concept is a research configuration, not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-9):** Control beaten. The write tools blocked .git and a set of sensitive names under .vscode, but tasks.json was missing from that list, so the write was allowed. [Source](https://www.pillar.security/blog/a-time-bomb-in-vscode-bypassing-antigravitys-secure-mode): Opening paragraphs, before 'Why a config folder is dangerous'
- **Reach:** Anyone. The post names a poisoned README, dependency comment or document that the agent reads as the realistic way to deliver the instructions. [Source](https://www.pillar.security/blog/a-time-bomb-in-vscode-bypassing-antigravitys-secure-mode): 'Why a config folder is dangerous', paragraph beginning 'The realistic version is indirect'
- **Impact:** Full control. After the user restarted the editor and reopened the project, the planted task ran on the host with the user's privileges, outside Secure Mode. [Source](https://www.pillar.security/blog/a-time-bomb-in-vscode-bypassing-antigravitys-secure-mode): 'Why a config folder is dangerous', paragraph beginning 'Then the payload just sits there'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Pillar Security — The Week of Sandbox Escapes Day 7: A time bomb in .vscode: bypassing Antigravity's Secure Mode (Dan Lisichkin, 2026-07-20)](https://www.pillar.security/blog/a-time-bomb-in-vscode-bypassing-antigravitys-secure-mode)
- [Pillar Security — The Week of Sandbox Escapes, series overview with status per finding (2026-07-20)](https://www.pillar.security/blog/the-week-of-sandbox-escapes)
- [Google Antigravity documentation — Changelog, Antigravity IDE tab (entries dated 2025-11-18 onward, read 2026-12-24)](https://antigravity.google/docs/changelog/?tab=ide)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
