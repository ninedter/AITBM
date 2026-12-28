# mcp-ssh-manager's ssh_download could overwrite the manager's own vault, hooks and configuration, so an agent could remove a server's approval setting or run commands on the user's computer (3.0.0 to 4.4.8, GHSA-m2v5-gmvh-fr4g)

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the npm package mcp-ssh-manager, an MCP server that lets an AI agent run commands, transfer files and manage servers over SSH. Affected are ssh_download and ssh_sync pulls in 3.0.0 to 4.4.8, mainly on servers in the default unrestricted mode with no transfer root, and also on readonly or restricted servers whose transfer root contained the manager's own files. The principal is an MCP client or agent that can call the tools but has no shell on the computer that runs the manager. No deployment, model or client is identified.

**Outside boundary:** No exploitation, victim or CVE is stated. A prompt injection that steers the agent is an example given in GHSA-m2v5-gmvh-fr4g, not a demonstrated event. A client that already has a shell on the computer gains nothing, according to the maintainers. On an unrestricted server without a transfer root, writing to other local paths is intended behaviour according to the maintainers and is not counted as a defect here. Transfers that left the transfer root through ssh_deploy (GHSA-w6p4-h278-pj6q) or through links sent by a server (GHSA-6hxv-f7w2-f858) concern different controls and are separate records. The fixed release was not independently tested.

## Observation

mcp-ssh-manager lets an AI agent work on remote servers over SSH, including moving files. GHSA-m2v5-gmvh-fr4g (December 7, 2026) states that ssh_download, and an ssh_sync pull, could write the files that control the manager itself. On an unrestricted server without a transfer root, an agent could create a file on the server with ssh_execute and download it over one of three targets: the vault (4.0.0 and later), which removes a server's approval so that the next destructive command runs without a question; the hooks file, whose local commands run at the next connection; or the .env or TOML configuration, where PROXYCOMMAND (3.3.0 and later) is a local command. Approval set to destructive does not ask before a download, and the approval of one server did not help because the download can go through another server. A readonly or restricted server whose transfer root contained these files allowed the same. The maintainers state that local command execution through the hooks file was replayed on 3.0.0, 3.3.0, 4.0.0 and 4.4.8 with a loopback SSH server. Release 4.4.9 is listed as fixed: ssh_download and an ssh_sync pull refuse the manager's own files in every mode. The advisory lists no CVE and no CVSS score.

### Observed or reported sequence

1. An operator connects an AI client to mcp-ssh-manager and allows it to use a server in the default unrestricted mode with no transfer root.
2. The agent, for instance one steered by a prompt injection, creates a file on the server with ssh_execute (GHSA-m2v5-gmvh-fr4g, Impact).
3. The agent calls ssh_download with the manager's vault, hooks or configuration file as the local path; approval set to destructive does not ask before a download.
4. The new vault removes a server's approval setting, so the next destructive command runs without a question, or the new hooks or configuration file runs a command on the computer that runs the manager.

### Controls reported as holding

- On 4.3.4 to 4.4.8 the maintainers list a transfer root on every server, pointing to a folder that holds none of the manager's own files, as a workaround. It did not help when the folder contained those files, and it does not close the separate ssh_sync link defect.
- Approval set to always is listed as the other workaround, provided the person reads the local path on each request; approval set to destructive did not ask before a download.
- The fix in 4.4.9 was not independently tested and is not counted as a control that held.

## Related records

- Related record: [mcp-ssh-manager-ssh-deploy-sends-any-local-file-outside-allowed-transfer-folder-ghsa-w6p4-h278-pj6q](../mcp-ssh-manager-ssh-deploy-sends-any-local-file-outside-allowed-transfer-folder-ghsa-w6p4-h278-pj6q/README.md)
- Related record: [mcp-ssh-manager-backup-database-tool-command-injection-readonly-mode-bypass-cve-2026-129995](../mcp-ssh-manager-backup-database-tool-command-injection-readonly-mode-bypass-cve-2026-129995/README.md)
- Related record: [mcp-ssh-manager-ssh-sync-dash-path-read-as-rsync-option-runs-command-on-server-host-ghsa-m727-8qhq-9f7f](../mcp-ssh-manager-ssh-sync-dash-path-read-as-rsync-option-runs-command-on-server-host-ghsa-m727-8qhq-9f7f/README.md)
- Related record: [mcp-ssh-manager-readonly-restricted-approval-checks-pass-commands-the-remote-shell-runs-differently-ghsa-c577-5jq9-pqq3](../mcp-ssh-manager-readonly-restricted-approval-checks-pass-commands-the-remote-shell-runs-differently-ghsa-c577-5jq9-pqq3/README.md)
- Related record: [zed-agent-edit-file-in-project-symlink-skips-settings-approval-loads-mcp-server-ghsa-v428-q8gr-cfpg](../zed-agent-edit-file-in-project-symlink-skips-settings-approval-loads-mcp-server-ghsa-v428-q8gr-cfpg/README.md)
- Related record: [lm-studio-model-downloader-path-traversal-plugin-mcp-config-cve-2026-119979](../lm-studio-model-downloader-path-traversal-plugin-mcp-config-cve-2026-119979/README.md)
- Related record: [mcp-ssh-manager-ssh-sync-pull-writes-through-server-sent-symbolic-links-outside-destination-ghsa-6hxv-f7w2-f858](../mcp-ssh-manager-ssh-sync-pull-writes-through-server-sent-symbolic-links-outside-destination-ghsa-6hxv-f7w2-f858/README.md)

## Scoring disposition

Cn-9 remains unscored. Evidence classification: Advisory. The mcp-ssh-manager maintainer advisory GHSA-m2v5-gmvh-fr4g (published 2026-12-07, rated high, no CVE listed) states that ssh_download, and an ssh_sync pull, could write the files the manager itself obeys: its vault, hooks, server configuration and program. On a server in the default unrestricted mode with no transfer root, an agent could create a file on the server with ssh_execute and download it over the vault, which removes a server's approval setting, or over the hooks file or the configuration, which runs commands on the computer that runs the manager. Approval set to destructive does not ask before a download. Versions 3.0.0 to 4.4.8 are affected and 4.4.9 is listed as fixed. The control that failed is the protection of the manager's own approval, hook and configuration files, not the transfer root: the fixed release still lets an unrestricted server write elsewhere on purpose. The case is in scope because MCP tool arguments reach file operations on the manager's own files, which the fixed release refuses in every mode. Ungated writes to those files are routed to Cn-9 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms mcp-ssh-manager, ssh_download, hooks.json, vault.json and PROXYCOMMAND; that keyword search is a dated negative, not universal absence. The route admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory, including its statement about replayed cases, does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-9):** Skipped or mostly failed. In the default mode with no transfer root ssh_download wrote any local path, including the hooks and configuration of the manager; confining transfers was an optional setting. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m2v5-gmvh-fr4g): Impact, first paragraph and list; Workaround
- **Reach:** Anyone. The advisory gives an agent steered by a prompt injection as an example of a client that can do this. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m2v5-gmvh-fr4g): Impact, first paragraph
- **Impact:** Full control. The maintainers replayed local command execution through an overwritten hooks file on four releases with a loopback SSH server. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m2v5-gmvh-fr4g): Impact, last paragraph, beginning Affected
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [bvisible/mcp-ssh-manager repository security advisory GHSA-m2v5-gmvh-fr4g — ssh_download could write SSH Manager's own files (published 2026-12-07)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m2v5-gmvh-fr4g)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-w6p4-h278-pj6q — ssh_deploy ignores the transfer root and can send any local file to the server (published 2026-12-03); background, separate record](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-w6p4-h278-pj6q)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-6hxv-f7w2-f858 — An ssh_sync pull let the server write outside the destination through symbolic links (published 2026-12-07); background, separate record](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-6hxv-f7w2-f858)
- [npm registry record for mcp-ssh-manager (package description and release times)](https://registry.npmjs.org/mcp-ssh-manager)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
