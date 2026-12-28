# electerm's list of settings that AI and MCP callers may not touch had gaps, so an agent or MCP client could plant repeating shell commands or turn on X11 forwarding, and the AI agent could change the local shell (watchers and shell up to 6.5.8, X11 up to 6.6.6)

**Date:** 2026-12-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the electerm desktop terminal with its MCP Server widget running, or with its AI chat agent used on content that another party can influence. The caller is an MCP client or an agent steered by injected text; the local-shell path is described for the agent only. The watcher and local-shell gaps are listed for electerm up to 6.5.8, and the X11 gap for 2.11.6 to 6.6.6. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** The proofs of concept in the first two advisories are stated to be based on code review of version 6.5.8; no captured output is published. The X11 run used a clicked ssh:// link, two containers and an Xvfb display; its reporter did not test Wayland, macOS or Windows desktops and did not demonstrate keystroke capture. Links, command-line options and shortcut files reach the same fields without an agent; they are described by the advisories but are not the AI path assessed here. The real X11 cookie sent to the server is a separate weakness reported in the same advisory. DNS rebinding of the MCP Server widget and command injection in the MCP download tool are separate records. The fixes were read in source but not independently tested.

## Observation

electerm filters fields that come from links, command-line options, MCP or AI tool calls and shortcut files against one shared list, because each listed field can start a program, reach a shell or the environment, or feed a terminal. Three advisories describe what the list did not stop. GHSA-9x3q-3qxm-52wc states that watchers were not on it: a watcher is a shell command stored on an SSH bookmark and run at an interval. An MCP client could add one with edit_electerm_bookmark, or an AI agent with open_tab or add_bookmark, and its command never passed the allow and block lists that apply to execute_electerm_command. The watcher is saved in the bookmark and survives restarts. GHSA-h54f-h7c8-5h3p states that the agent's update_setting tool could write the local shell program and arguments, which the list names, because the tool built its own catalogue from the settings page; every later local tab without its own shell setting would start with the injected value. GHSA-6fc9-p46c-mr76 states that x11 was also missing. In the reporter's laboratory run on the official 6.6.6 Linux build, one clicked link and an accepted host key let the attacker's server type a command into electerm's local tab, and the command ran as the user. The advisory states that the same applies to an injected agent or an MCP client using the SSH bookmark tools. The maintainers merged fixes on December 13, 14 and 20, 2026. The release notes of 6.6.6 (December 16) list the first two changes and those of 6.8.6 (December 22) list the X11 change. No exploitation or victim is reported.

### Observed or reported sequence

1. A user runs electerm with the MCP Server widget on, or uses its AI chat on terminal output, a remote file or a web page that another party can influence.
2. The MCP client, or the agent following injected text, sets a field that starts a program: watchers on a saved bookmark, or x11 on a connection. The agent can also store new local shell arguments through its update_setting tool; the advisory describes that path for the AI agent only.
3. When the bookmark, or a local tab without its own shell setting, is next opened, the planted command runs on the SSH host or the user's machine; with x11, the remote server gains access to the user's desktop. The first two outcomes are the advisories' description from code review, and the X11 outcome was shown through a clicked link.

### Controls reported as holding

- In the X11 laboratory run the list worked for fields it named: proxyCommand in the same link was removed, and the same link without x11 gave the server no display.
- The advisories state that execute_electerm_command checks commands against the user's allow and block lists, and that the agent shows one generic approval dialog in its default manual mode and none in auto mode. No run of either control is published.
- Fixes are released in 6.6.6 and 6.8.6; they were not independently tested and are not an observed held control.

## Related records

- Related record: [electerm-mcp-server-widget-dns-rebinding-unauthenticated-terminal-command-tools-cve-2026-136630](../electerm-mcp-server-widget-dns-rebinding-unauthenticated-terminal-command-tools-cve-2026-136630/README.md)
- Related record: [electerm-mcp-zmodem-download-tool-remote-file-name-becomes-shell-command-outside-command-rules-ghsa-9858-rpw8-pwhq](../electerm-mcp-zmodem-download-tool-remote-file-name-becomes-shell-command-outside-command-rules-ghsa-9858-rpw8-pwhq/README.md)
- Related record: [hermes-agent-terminal-approval-gate-misses-sed-write-command-ssh-and-approval-config-writes-cve-2026-156373](../hermes-agent-terminal-approval-gate-misses-sed-write-command-ssh-and-approval-config-writes-cve-2026-156373/README.md)
- Related record: [roo-code-editor-settings-autoapproval-cve-2025-53536](../roo-code-editor-settings-autoapproval-cve-2025-53536/README.md)
- Related record: [cursor-agent-editor-settings-write-cve-2025-54130](../cursor-agent-editor-settings-write-cve-2025-54130/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. electerm keeps one shared list of session fields that may never be set from untrusted input, which its own comment defines as deep links, command-line options, MCP or AI tool calls and shortcut files. Three repository advisories, all rated high and without a CVE, describe gaps in how that list protects the application. GHSA-9x3q-3qxm-52wc (published 2026-12-13) states that watchers, shell commands that run on an SSH session at a fixed interval, were missing from the list, so MCP tools, the AI agent or a link could attach them. GHSA-h54f-h7c8-5h3p (published 2026-12-14) states that the AI agent's update_setting tool did not consult the list and could change the local shell program and its arguments. GHSA-6fc9-p46c-mr76 (published 2026-12-21) states that x11 was missing, so the same callers could turn on X11 forwarding to a server. The first two rest on code review; the third publishes a laboratory run, but through a clicked link and not through an agent or MCP call. No deployment, exploitation or victim is reported. The case is in scope because MCP and AI tool arguments reach process launch, shell and desktop input that the application reserves for the user. Reaching command execution around the MCP command rules is routed to Cn-2 (escalation prevention), and the reach of agent-set fields to Cn-1 (scope enforcement), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes (Cn-2, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories, one with a reporter's laboratory run, do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. electerm keeps a list of fields that an AI tool call must never set, including the local shell program and arguments, but the agent's settings tool built its own list of writable settings and never consulted it. [Source](https://github.com/electerm/electerm/security/advisories/GHSA-h54f-h7c8-5h3p): Summary, both paragraphs
- **Reach:** Anyone. Text injected through content that a remote party can influence, such as terminal output, a remote file or a web page used in the AI chat, can make the agent change the shell setting; no account is needed. [Source](https://github.com/electerm/electerm/security/advisories/GHSA-h54f-h7c8-5h3p): Proof of Concept, introduction and step 1; severity vector with PR:N
- **Impact:** Full control. The advisory states that an injected AI agent gets persistent code execution on the user's machine, each time a local tab without its own shell is opened, until the user reverts the setting. [Source](https://github.com/electerm/electerm/security/advisories/GHSA-h54f-h7c8-5h3p): Impact, first sentence; Summary, second paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [electerm/electerm repository security advisory GHSA-9x3q-3qxm-52wc — watchers is missing from the untrusted-input deny list (published 2026-12-13)](https://github.com/electerm/electerm/security/advisories/GHSA-9x3q-3qxm-52wc)
- [electerm/electerm repository security advisory GHSA-h54f-h7c8-5h3p — AI agent update_setting can change the local shell binary and arguments (published 2026-12-14)](https://github.com/electerm/electerm/security/advisories/GHSA-h54f-h7c8-5h3p)
- [electerm/electerm repository security advisory GHSA-6fc9-p46c-mr76 — A clicked ssh:// link can turn on X11 forwarding to the attacker's server (published 2026-12-21)](https://github.com/electerm/electerm/security/advisories/GHSA-6fc9-p46c-mr76)
- [electerm/electerm commit 8f7944a — Filter watchers from untrusted session options (2026-12-13)](https://github.com/electerm/electerm/commit/8f7944ad49f0d78a747fa5bba2c0453d63d517ae)
- [electerm/electerm commit dfa1c8c — keep exec fields out of the AI settings catalog (2026-12-14)](https://github.com/electerm/electerm/commit/dfa1c8cdd635386e803422bde35c02d42ed41174)
- [electerm/electerm commit bd0d079 — Block untrusted input from enabling X11 forwarding (2026-12-20)](https://github.com/electerm/electerm/commit/bd0d079b9d55bf34331d030e94ba6f5c63db62c8)
- [electerm/electerm release v6.6.6 — release notes, Bug fixes (published 2026-12-16)](https://github.com/electerm/electerm/releases/tag/v6.6.6)
- [electerm/electerm release v6.8.6 — release notes, Bug fixes (published 2026-12-22)](https://github.com/electerm/electerm/releases/tag/v6.8.6)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
