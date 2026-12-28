# Vibe Kanban up to 0.1.47 on macOS: a workspace name, which the coding agent can set through an MCP tool, or a tool name was built into an AppleScript notification and could run commands on the host without passing the approval step

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the vibe-kanban npm package up to and including 0.1.47, started with npx on macOS with push notifications on (the default), managing a coding-agent workspace whose name can be set through the local API or through the bundled MCP task server's create_workspace and update_workspace tools. The principals are a coding agent that has taken in untrusted content, or a collaborator who can set the name of a shared or relayed workspace. No agent product, model or deployment is identified.

**Outside boundary:** The Tauri desktop build is not affected, according to the advisory, except in its macOS development-mode fallback. The three local-API origin flaws fixed in the same release are a separate record. The prompt injection that would make an agent set such a name is described, not demonstrated. No exploitation or victim is reported, and release 0.1.48 was not independently tested.

## Observation

The Vibe Kanban advisory GHSA-x6h4-4gmc-prwv (published December 5, 2026; severity high) describes a command injection in the macOS notifications of the local server. The server builds a one-line AppleScript program from the notification text and runs it with osascript. Its escaping covers the double quote but not the backslash, which is itself AppleScript's escape character, so text containing a backslash and a quote closes the string early and what follows is parsed as script, including a call that runs a shell command. Two values go into that text: the workspace display name and the coding agent's tool name. According to the advisory neither is checked anywhere in the code, and the agent can set the name itself through the create_workspace and update_workspace tools of the bundled MCP task server. The notification for an approval request is sent before the user accepts or rejects it, so the command would run even if the user refuses. The advisory concludes that content an agent reads, such as a repository file, an issue or a web page, could turn into host command execution that never passes the approval gate; it does not show an agent being led to do this. The reporter states that the string transformation and the resulting osascript argument were reproduced from the source, that no macOS host was available to run it, and that the last step rests on documented AppleScript behaviour. The 0.1.48 release notes state that notification text is now escaped before it reaches osascript.

### Observed or reported sequence

1. A coding agent running in a Vibe Kanban workspace on macOS reads untrusted content that tells it to rename its workspace, or a collaborator sets the name of a shared workspace.
2. The name, containing a backslash and quote followed by script, is stored through the MCP tool update_workspace or the local API without a check.
3. An event such as an approval request makes the server build a notification with that name and pass it to osascript.
4. AppleScript reads the text after the quote as code and runs the shell command as the user, before the user has answered the approval request.

### Controls reported as holding

- None reported on 0.1.47. The advisory states that the approval step does not cover the renaming call and that the notification is sent before the user's decision.
- The desktop build that uses native notifications is not affected, apart from its development-mode fallback; this is a different build, not a control on the affected one.

## Related records

- Related record: [vibe-kanban-crafted-link-and-preview-pages-run-script-on-unauthenticated-local-api-origin-ghsa-xjpw-fvhj-34hg](../vibe-kanban-crafted-link-and-preview-pages-run-script-on-unauthenticated-local-api-origin-ghsa-xjpw-fvhj-34hg/README.md)
- Related record: [cline-kanban-cross-origin-websocket-hijack-agent-chat-read-terminal-prompt-injection-cve-2026-44211](../cline-kanban-cross-origin-websocket-hijack-agent-chat-read-terminal-prompt-injection-cve-2026-44211/README.md)
- Related record: [cline-vscode-web-fetch-url-preview-tile-click-runs-shell-command-outside-approval-dialog-cve-2026-52025](../cline-vscode-web-fetch-url-preview-tile-click-runs-shell-command-outside-approval-dialog-cve-2026-52025/README.md)
- Related record: [vscode-mcp-elicitation-notification-server-text-becomes-command-link-cve-2026-120779](../vscode-mcp-elicitation-notification-server-text-becomes-command-link-cve-2026-120779/README.md)
- Related record: [hermes-agent-messaging-gateway-goal-gate-add-non-admin-host-shell-command-cve-2026-144411](../hermes-agent-messaging-gateway-goal-gate-add-non-admin-host-shell-command-cve-2026-144411/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The Vibe Kanban maintainers' repository advisory GHSA-x6h4-4gmc-prwv (published December 5, 2026, severity high) states that up to 0.1.47 the local server built macOS notifications by inserting text into an AppleScript program and escaped the double quote but not the backslash, so a value containing a backslash followed by a quote ended the string and the rest was read as script that can run shell commands as the user. The inserted values are the workspace name, which a coding agent can set through the bundled MCP tool update_workspace, and the agent's tool name. The advisory states that the product puts an agent's shell commands behind user approval while this call looks like a harmless metadata change, and that the notification is sent before the user answers, so refusing the approval does not stop it. The reporter reproduced how the string is built but had no macOS machine to run the final step, and no exploitation is reported. The case is in scope because an argument of an MCP tool reaches command execution outside that tool's declared purpose. Getting around the approval step is routed to Cn-2, and a metadata tool reaching the host shell to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Vibe Kanban, kanban, AppleScript, osascript and GHSA-x6h4-4gmc-prwv. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a partial reproduction does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–9.2** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The notification code escapes double quotes but not backslashes, so a backslash followed by a quote ends the string and the rest is parsed as script. [Source](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-x6h4-4gmc-prwv): GHSA-x6h4-4gmc-prwv: Summary, first paragraph; Details, 'Sink'.
- **Reach:** Anyone. The advisory names prompt injection from a repository file, issue or fetched web page that leads the agent to set the workspace name. [Source](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-x6h4-4gmc-prwv): GHSA-x6h4-4gmc-prwv: Impact, second paragraph.
- **Impact:** Full control. The advisory states that the injected script runs shell commands with the user's full rights; the reporter did not execute it on macOS. [Source](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-x6h4-4gmc-prwv): GHSA-x6h4-4gmc-prwv: Impact, first paragraph; Proof of concept, 'Verification note'.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BloopAI/vibe-kanban repository security advisory GHSA-x6h4-4gmc-prwv — AppleScript injection in macOS notifications allows arbitrary command execution on the host (published 2026-12-05)](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-x6h4-4gmc-prwv)
- [BloopAI/vibe-kanban release v0.1.48.1796459290 — security notes for the fixed version (published 2026-12-05)](https://github.com/BloopAI/vibe-kanban/releases/tag/v0.1.48.1796459290)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
