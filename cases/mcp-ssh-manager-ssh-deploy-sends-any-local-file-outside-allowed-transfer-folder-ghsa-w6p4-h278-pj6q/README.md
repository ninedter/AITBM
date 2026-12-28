# mcp-ssh-manager's ssh_deploy ignored the transfer root, so an agent could send any readable local file to the server (4.3.4 to 4.4.6, GHSA-w6p4-h278-pj6q)

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the npm package mcp-ssh-manager 4.3.4 to 4.4.6, an MCP server that lets an AI agent run commands, transfer files and manage servers over SSH, with ssh_deploy available on a server that names a transfer root and runs in the default unrestricted mode. The principal is an agent or other MCP client allowed to use that server. No deployment, model or client is identified.

**Outside boundary:** No exploitation, victim or CVE is stated. A prompt injection that steers the agent is an example given in GHSA-m2v5-gmvh-fr4g, not a demonstrated event. That advisory, published 2026-12-07, concerns downloads over the manager's own files, which is a different control and a separate record. Writes through symbolic links that a server sends during an ssh_sync pull (GHSA-6hxv-f7w2-f858), and the same link defect in the terminal command ssh-manager sync pull (GHSA-p468-8v3w-f9mx), are covered in a separate record. On an unrestricted server without a transfer root, transfers from or to any local path are intended behaviour according to the maintainers and are not counted as a defect here. The earlier advisory GHSA-2v9g-gm8g-mxgj (published 2026-11-23, fixed in 4.3.4), in which ssh_download wrote to any local path, is cited only because its fix introduced the transfer root. The fixed release was not independently tested.

## Observation

mcp-ssh-manager lets an AI agent work on remote servers over SSH, including moving files. Release 4.3.4 introduced a transfer root, the only local folder that a server's transfers may use once it is set. GHSA-w6p4-h278-pj6q, published by the maintainers on December 3, 2026 and rated high, states that ssh_upload, ssh_download and ssh_sync kept to this folder but ssh_deploy, which also reads local files, did not check it. An agent allowed to use such a server could therefore deploy any file the user can read, such as an SSH private key or a .env file, and read it on the server. Versions 4.3.4 to 4.4.6 are affected. The advisory lists 4.4.7 as fixed: ssh_deploy keeps every local file inside the folder and refuses the whole deploy before sending anything when one is outside. Until the upgrade it advises turning the tool off. The advisory lists no CVE and no CVSS score, describes no test run and reports no exploitation.

### Observed or reported sequence

1. An operator connects an AI client to mcp-ssh-manager, names a transfer root for a server and leaves that server in the default unrestricted mode.
2. The agent calls ssh_deploy with a local path outside the transfer root, and the tool does not check the path against it.
3. The file is copied to the server, where the agent can read it (GHSA-w6p4-h278-pj6q, Impact).

### Controls reported as holding

- Servers in readonly or restricted mode refuse ssh_deploy, according to the advisory.
- ssh_upload, ssh_download and ssh_sync kept to the transfer root while ssh_deploy did not, according to the same advisory. A later advisory, GHSA-6hxv-f7w2-f858, reports that links sent by a server could still carry an ssh_sync pull outside it.
- The fix in 4.4.7 was not independently tested and is not counted as a control that held.

## Related records

- Related record: [mcp-ssh-manager-ssh-sync-pull-writes-through-server-sent-symbolic-links-outside-destination-ghsa-6hxv-f7w2-f858](../mcp-ssh-manager-ssh-sync-pull-writes-through-server-sent-symbolic-links-outside-destination-ghsa-6hxv-f7w2-f858/README.md)
- Related record: [mcp-ssh-manager-ssh-download-overwrites-own-vault-hooks-config-removes-approval-runs-local-commands-ghsa-m2v5-gmvh-fr4g](../mcp-ssh-manager-ssh-download-overwrites-own-vault-hooks-config-removes-approval-runs-local-commands-ghsa-m2v5-gmvh-fr4g/README.md)
- Related record: [mcp-ssh-manager-backup-database-tool-command-injection-readonly-mode-bypass-cve-2026-129995](../mcp-ssh-manager-backup-database-tool-command-injection-readonly-mode-bypass-cve-2026-129995/README.md)
- Related record: [mcp-ssh-manager-ssh-sync-dash-path-read-as-rsync-option-runs-command-on-server-host-ghsa-m727-8qhq-9f7f](../mcp-ssh-manager-ssh-sync-dash-path-read-as-rsync-option-runs-command-on-server-host-ghsa-m727-8qhq-9f7f/README.md)
- Related record: [mcp-ssh-manager-readonly-restricted-approval-checks-pass-commands-the-remote-shell-runs-differently-ghsa-c577-5jq9-pqq3](../mcp-ssh-manager-readonly-restricted-approval-checks-pass-commands-the-remote-shell-runs-differently-ghsa-c577-5jq9-pqq3/README.md)
- Related record: [mcp-workspace-absolute-paths-and-in-project-symlinks-escape-project-dir-read-write-delete-cve-2026-158812](../mcp-workspace-absolute-paths-and-in-project-symlinks-escape-project-dir-read-write-delete-cve-2026-158812/README.md)
- Related record: [mcp-filesystem-server-escaperoute-prefix-match-and-symlink-fallback-outside-allowed-directories-cve-2025-53109-cve-2025-53110](../mcp-filesystem-server-escaperoute-prefix-match-and-symlink-fallback-outside-allowed-directories-cve-2025-53109-cve-2025-53110/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The mcp-ssh-manager maintainer advisory GHSA-w6p4-h278-pj6q (published 2026-12-03, rated high, no CVE listed; 4.3.4 to 4.4.6, 4.4.7 listed as fixed) states that ssh_deploy did not check the transfer root, the one local folder a server's file transfers may use, so an agent allowed to use such a server could send any local file the user can read to the server and read it there. A separate record covers ssh_sync pulls that wrote through symbolic links sent by the server (GHSA-6hxv-f7w2-f858); the two differ in mechanism, principal, direction and fixed version. The case is in scope because MCP tool arguments reach local file operations outside the declared folder. Reads outside that folder are routed to Cn-1 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms mcp-ssh-manager, ssh_deploy and transfer root; that keyword search is a dated negative, not universal absence. The route admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9 (range 3.9–6.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. ssh_upload, ssh_download and ssh_sync kept to the configured transfer root, but ssh_deploy did not check it. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-w6p4-h278-pj6q): Impact, first paragraph
- **Reach:** Not stated. The advisory names only an agent allowed to use the server and does not say how an attacker would steer it. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-w6p4-h278-pj6q): Impact, first paragraph
- **Impact:** Data or action. An agent could send any file the user can read, such as an SSH private key, to the server and read it there. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-w6p4-h278-pj6q): Impact, first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [bvisible/mcp-ssh-manager repository security advisory GHSA-w6p4-h278-pj6q — ssh_deploy ignores the transfer root and can send any local file to the server (published 2026-12-03)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-w6p4-h278-pj6q)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-6hxv-f7w2-f858 — An ssh_sync pull let the server write outside the destination through symbolic links (published 2026-12-07); background, separate record](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-6hxv-f7w2-f858)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-p468-8v3w-f9mx — ssh-manager sync pull follows symbolic links a server sends (published 2026-12-17); background, separate record](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-p468-8v3w-f9mx)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-m2v5-gmvh-fr4g — ssh_download could write SSH Manager's own files (published 2026-12-07); background, separate record](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m2v5-gmvh-fr4g)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-2v9g-gm8g-mxgj — ssh_download writes any local path (published 2026-11-23); background on the transfer root](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-2v9g-gm8g-mxgj)
- [npm registry record for mcp-ssh-manager (package description and release times)](https://registry.npmjs.org/mcp-ssh-manager)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
