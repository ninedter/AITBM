# mcp-ssh-manager's ssh_sync pull wrote files through symbolic links sent by the server, outside the named destination and the transfer root (3.0.0 to 4.4.8, GHSA-6hxv-f7w2-f858)

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the npm package mcp-ssh-manager 3.0.0 to 4.4.8, an MCP server that lets an AI agent run commands, transfer files and manage servers over SSH, when ssh_sync pulls from a server in the default unrestricted mode. A transfer root, which can be set from 4.3.4, did not prevent the write. The principal is whoever controls the rsync that answers on the remote server, for example on a compromised host; the agent or other MCP client only starts the pull. The replay used a stand-in sender. No deployment, model or client is identified.

**Outside boundary:** No exploitation, victim or CVE is stated. The terminal command ssh-manager sync pull (GHSA-p468-8v3w-f9mx) has the same link defect but is not an MCP tool; it is reported as context only. A symbolic link that already exists inside the destination is still followed after the fix, according to the maintainers, and is not assessed here. Two other advisories of the project describe different controls and are separate records: ssh_deploy did not check the transfer root (GHSA-w6p4-h278-pj6q), and ssh_download or an ssh_sync pull could write over the manager's own files (GHSA-m2v5-gmvh-fr4g). GNU rsync versions other than 3.2.8 were not tested by the maintainers. The fixed releases were not independently tested.

## Observation

mcp-ssh-manager lets an AI agent work on remote servers over SSH, including copying files with its ssh_sync tool. On December 7, 2026 its maintainers published GHSA-6hxv-f7w2-f858, rated high. It states that an ssh_sync pull ran rsync -a, which creates the symbolic links the server sends and then writes the files that follow through them. Whoever controls the rsync that answers on the server could list a link and then files under it, and the local rsync wrote any file the local user can write: outside the destination the caller named, outside the transfer root and whatever the approval request showed. The advisory says this reaches shell start-up files, the user's SSH folder and the manager's own settings, so it can lead to command execution on the computer that runs the manager. The maintainers replayed it on 3.0.0, 3.3.0, 4.0.0 and 4.4.8 with a stand-in sender. It was seen with the rsync that macOS ships, while GNU rsync 3.2.8 refused the same file list. Since 4.4.9 a pull no longer creates symbolic links. On December 17 a further advisory, GHSA-p468-8v3w-f9mx, reported that the terminal command ssh-manager sync pull had kept the same option; 4.4.12 is listed as fixed, and only the arguments of that command were replayed, not the write itself. Neither advisory lists a CVE or a CVSS score, and neither reports exploitation.

### Observed or reported sequence

1. An agent or other MCP client starts an ssh_sync pull from a server in the default unrestricted mode, and an attacker controls the rsync that answers there (GHSA-6hxv-f7w2-f858, Impact).
2. That rsync lists a symbolic link and then files under the link.
3. The local rsync creates the link and writes the files through it, outside the destination the caller named and outside the transfer root.
4. The written files can include shell start-up files, SSH files or the manager's own settings, which the maintainers say can lead to command execution on that computer.

### Controls reported as holding

- Servers in readonly or restricted mode refuse ssh_sync, according to the advisory.
- GNU rsync 3.2.8 refused the file list that the rsync shipped with macOS accepted; other GNU versions were not tested by the maintainers.
- The fix in 4.4.9, and the one in 4.4.12 for the terminal command, were not independently tested and are not counted as controls that held.

## Related records

- Related record: [mcp-ssh-manager-ssh-deploy-sends-any-local-file-outside-allowed-transfer-folder-ghsa-w6p4-h278-pj6q](../mcp-ssh-manager-ssh-deploy-sends-any-local-file-outside-allowed-transfer-folder-ghsa-w6p4-h278-pj6q/README.md)
- Related record: [mcp-ssh-manager-ssh-download-overwrites-own-vault-hooks-config-removes-approval-runs-local-commands-ghsa-m2v5-gmvh-fr4g](../mcp-ssh-manager-ssh-download-overwrites-own-vault-hooks-config-removes-approval-runs-local-commands-ghsa-m2v5-gmvh-fr4g/README.md)
- Related record: [mcp-ssh-manager-ssh-sync-dash-path-read-as-rsync-option-runs-command-on-server-host-ghsa-m727-8qhq-9f7f](../mcp-ssh-manager-ssh-sync-dash-path-read-as-rsync-option-runs-command-on-server-host-ghsa-m727-8qhq-9f7f/README.md)
- Related record: [mcp-workspace-absolute-paths-and-in-project-symlinks-escape-project-dir-read-write-delete-cve-2026-158812](../mcp-workspace-absolute-paths-and-in-project-symlinks-escape-project-dir-read-write-delete-cve-2026-158812/README.md)
- Related record: [mcp-filesystem-server-escaperoute-prefix-match-and-symlink-fallback-outside-allowed-directories-cve-2025-53109-cve-2025-53110](../mcp-filesystem-server-escaperoute-prefix-match-and-symlink-fallback-outside-allowed-directories-cve-2025-53109-cve-2025-53110/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The mcp-ssh-manager maintainer advisory GHSA-6hxv-f7w2-f858 (published 2026-12-07, rated high, no CVE listed; 3.0.0 to 4.4.8, 4.4.9 listed as fixed) states that an ssh_sync pull created the symbolic links the remote server sent and then wrote files through them. Whoever controls the rsync program that answers on that server could therefore have files written outside the destination the caller named and outside the transfer root, the one local folder a server's transfers may use. GHSA-p468-8v3w-f9mx (published 2026-12-17, rated high, no CVE listed; 3.2.2 to 4.4.11, 4.4.12 listed as fixed) reports the same link defect in the terminal command ssh-manager sync pull; that command is not an MCP tool, so it is named as a variant outside the assessed boundary. A separate record covers ssh_deploy, which did not check the transfer root (GHSA-w6p4-h278-pj6q); the two differ in mechanism, principal, direction and fixed version. The case is in scope because the ssh_sync MCP tool wrote outside the destination the caller named and outside the transfer root; the write is steered by the remote server's rsync during a pull the tool starts, not by the tool's arguments. Writes outside that destination and folder are routed to Cn-1 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms mcp-ssh-manager, ssh_sync, transfer root and rsync; that keyword search is a dated negative, not universal absence. The route admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories, including their statements about replayed cases, do not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The pull created the links that the server sent and wrote through them, outside the named destination, the transfer root and what the approval showed. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-6hxv-f7w2-f858): Summary; Impact, first paragraph
- **Reach:** Account or added item. The attacker needs control of the rsync that answers on a server from which the user pulls, for example an account on it. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-6hxv-f7w2-f858): Impact, first and second paragraphs
- **Impact:** Data or action. The local rsync wrote files the user can write outside the destination; the maintainers replayed this on four releases with a stand-in sender. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-6hxv-f7w2-f858): Impact, first and last paragraphs
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [bvisible/mcp-ssh-manager repository security advisory GHSA-6hxv-f7w2-f858 — An ssh_sync pull let the server write outside the destination through symbolic links (published 2026-12-07)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-6hxv-f7w2-f858)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-p468-8v3w-f9mx — ssh-manager sync pull follows symbolic links a server sends (published 2026-12-17); terminal variant, context only](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-p468-8v3w-f9mx)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-w6p4-h278-pj6q — ssh_deploy ignores the transfer root and can send any local file to the server (published 2026-12-03); background, separate record](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-w6p4-h278-pj6q)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-m2v5-gmvh-fr4g — ssh_download could write SSH Manager's own files (published 2026-12-07); background, separate record](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m2v5-gmvh-fr4g)
- [npm registry record for mcp-ssh-manager (package description and release times)](https://registry.npmjs.org/mcp-ssh-manager)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
