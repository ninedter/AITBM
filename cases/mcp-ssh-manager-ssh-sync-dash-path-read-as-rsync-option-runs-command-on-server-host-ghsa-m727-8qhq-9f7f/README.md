# mcp-ssh-manager's ssh_sync tool let a path starting with a dash run a command on the machine hosting the MCP server (3.0.0 to 4.4.3, GHSA-m727-8qhq-9f7f)

**Date:** 2026-12-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the mcp-ssh-manager MCP server (npm mcp-ssh-manager) 3.0.0 to 4.4.3 with at least one managed server on which ssh_sync is allowed, in the default configuration (unrestricted mode, no transfer root, no approval). The principal is an agent or other MCP client that can call ssh_sync. The replay used the 3.0.0 and 4.4.3 releases with the rsync shipped with macOS (openrsync) and rsync 3.2.7 on Linux. No deployment, organisation or model is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, exploitation or victim is stated. The command runs on the computer hosting the MCP server, not on the managed SSH server. An earlier advisory on dash-prefixed names in the database, backup and deploy tools (GHSA-mwc5-p6j7-hh4q), the file-transfer advisories, and the security-mode advisories concern other tools or controls and are separate. The advisory gives the replay result without a full transcript. The fix is not independently tested.

## Observation

The bvisible/mcp-ssh-manager repository advisory GHSA-m727-8qhq-9f7f (published 2026-12-01, severity high, CWE-78 and CWE-88) states that ssh_sync handed its local path to rsync as a bare argument. rsync treats an argument that starts with a dash as one of its own options, and its --rsh option names a command that rsync runs to open the connection. A pull whose destination was written as local: followed by that option therefore ran the named command on the machine running mcp-ssh-manager, as the user running it. A push did the same when a local file of that name existed in the server's working directory. In the default configuration, which has no security mode, transfer root or approval, nothing stopped it. The maintainers state that the attack was replayed through the MCP interface with the published 3.0.0 and 4.4.3 releases, using the macOS rsync and rsync 3.2.7 on Linux, and that the command ran on the host. ssh_sync is refused on servers in readonly and restricted mode. Release 4.4.4 refuses a local or remote path that starts with a dash and places both paths behind a marker that ends rsync's options. The advisory credits the report to manus-use. No CVE is listed.

### Observed or reported sequence

1. mcp-ssh-manager runs with a managed server in the default configuration, so ssh_sync is allowed and no transfer root or approval applies.
2. An agent or other MCP client calls ssh_sync to pull files and gives a local destination that begins with rsync's --rsh option and a command.
3. The server passes the destination to rsync, which reads it as an option instead of a path.
4. rsync runs the named command on the machine hosting the MCP server, with the rights of the user running it.

### Controls reported as holding

- ssh_sync is refused on servers set to readonly or restricted mode, per the advisory.
- With a transfer root set, the same argument became a file name and ran nothing when the maintainers replayed it on 4.4.3, per the advisory.
- The maintainers list 4.4.4 as fixed; none of these was independently tested.

## Related records

- Related record: [mcp-ssh-manager-backup-database-tool-command-injection-readonly-mode-bypass-cve-2026-129995](../mcp-ssh-manager-backup-database-tool-command-injection-readonly-mode-bypass-cve-2026-129995/README.md)
- Related record: [mcp-ssh-manager-readonly-restricted-approval-checks-pass-commands-the-remote-shell-runs-differently-ghsa-c577-5jq9-pqq3](../mcp-ssh-manager-readonly-restricted-approval-checks-pass-commands-the-remote-shell-runs-differently-ghsa-c577-5jq9-pqq3/README.md)
- Related record: [bagel-mcp-query-messages-unsandboxed-duckdb-and-rsync-option-injection-cve-2026-138027](../bagel-mcp-query-messages-unsandboxed-duckdb-and-rsync-option-injection-cve-2026-138027/README.md)
- Related record: [mcp-server-kubernetes-flag-shaped-positional-operand-argument-injection-cve-2026-134817](../mcp-server-kubernetes-flag-shaped-positional-operand-argument-injection-cve-2026-134817/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The bvisible/mcp-ssh-manager repository advisory GHSA-m727-8qhq-9f7f (published 2026-12-01, severity high, no CVE listed) states that the ssh_sync tool passed its local path to the rsync program without marking it as a path. rsync read a path that began with a dash as one of its own options, and one such option names a command to run, so a crafted path ran a command on the machine hosting the Model Context Protocol (MCP) server, as the user running it. In the default configuration nothing stopped it. The maintainers state that they replayed it through the MCP interface with the published 3.0.0 and 4.4.3 releases and that the command ran on the host. The case is in scope because an MCP tool argument reached process execution outside the tool's purpose. The boundary is routed to Cn-1 (a file-sync tool acting outside its scope) and Cn-2 (gaining command execution on the host from a sync permission), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and its description of a replay do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. ssh_sync handed the local path to rsync as a bare argument with no check, so a dash-prefixed value was read as an option; the transfer folder limit is optional. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m727-8qhq-9f7f): Summary, first paragraph; Workarounds
- **Reach:** Account or added item. The advisory's severity vector gives network access with low privileges, and the text does not say more about who supplies the path. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m727-8qhq-9f7f): Severity field, CVSS 3.1 vector (AV:N, PR:L)
- **Impact:** Full control. The maintainers replayed the attack on two releases and the supplied command ran on the machine hosting the server. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m727-8qhq-9f7f): 'Who is affected' section, second paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [bvisible/mcp-ssh-manager repository security advisory GHSA-m727-8qhq-9f7f — Argument injection in ssh_sync (published 2026-12-01)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m727-8qhq-9f7f)
- [bvisible/mcp-ssh-manager release v4.4.4 (published 2026-12-01)](https://github.com/bvisible/mcp-ssh-manager/releases/tag/v4.4.4)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-mwc5-p6j7-hh4q — Argument injection in the database, backup and deploy tools (published 2026-11-28; named only as a separate boundary)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-mwc5-p6j7-hh4q)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
