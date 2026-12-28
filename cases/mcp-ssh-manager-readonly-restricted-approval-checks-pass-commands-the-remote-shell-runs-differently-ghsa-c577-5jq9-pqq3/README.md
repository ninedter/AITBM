# mcp-ssh-manager's readonly, restricted and approval checks passed agent commands that the remote shell then ran differently (3.5.0 to 4.4.15, six advisories, GHSA-c577-5jq9-pqq3 and others)

**Date:** 2026-12-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the mcp-ssh-manager MCP server (npm mcp-ssh-manager) from 3.5.0, the first release with the readonly and restricted modes, to 4.4.15, managing at least one server set to readonly or restricted, or, from 4.0.0, one whose destructive commands need human approval. The principal is an agent or other MCP client that may send commands to that server. Each advisory has its own affected range and fixed release. Servers without a mode or approval have no such check and are not part of this boundary. No deployment, organisation or model is identified.

**Outside boundary:** These are maintainer repository advisories; no CVE, exploitation or victim is stated. Other advisories on the same modes are not assessed in this record. Among those published before December 2026, GHSA-86xm-rv3h-r4f2 and GHSA-4fp4-fggm-cf5c describe the same kind of mismatch, and GHSA-rfxw-26h6-7w42 describes allow patterns that let appended commands through because they were not anchored. GHSA-hv62-w4vq-89rp (published 2026-12-07) is also not assessed: it describes a command alias that could be rewritten while its approval was open, and tunnel creation that the readonly and restricted modes did not check. The command injection in the backup and database tools, the MongoDB query filter and the file-transfer advisories are also not covered here. The maintainers describe the modes as a safeguard and not as a sandbox, and list spellings that remain outside their reach. The fixes are not independently tested.

## Observation

Six bvisible/mcp-ssh-manager repository advisories describe ways past the checks that limit an agent on a managed server. (1) GHSA-c577-5jq9-pqq3 (2026-12-02, medium, fixed in 4.4.5): readonly missed a destructive command inside a subshell, a brace group or behind a reserved word; restricted refused all of those lines. (2) GHSA-m8j2-5c59-g666 (2026-12-08, high, fixed in 4.4.10): in a persistent session, history expansion or control characters changed a line after it had been checked, while the approval card and the audit log showed the line as typed. (3) GHSA-m78v-cj8x-vppq (2026-12-08, high, fixed in 4.4.10): quotes, backslashes, line breaks and redirections hid a command from the checks. (4) GHSA-fvqx-3723-q9wg (2026-12-18, high, fixed in 4.4.13): nine more spellings still passed in 4.4.12. (5) GHSA-j939-75j9-hm29 (2026-12-19, high, fixed in 4.4.14): readonly let a redirection write outside /tmp when the target was relative or written with ~/ or /tmp/../. (6) GHSA-5cpg-vc9p-rf7p (2026-12-22, high, fixed in 4.4.16): on Windows servers the check used Linux quoting rules, so a second command could be carried past it. Advisories 4 to 6 describe replays by the maintainers, some with the policy functions and a local shell instead of a full server. Several name an assistant steered by untrusted content as the way such a command could arrive. No CVE is listed for any of them.

### Observed or reported sequence

1. An operator sets a managed server to readonly or restricted, or requires approval for destructive commands, so that an agent can use it with limits.
2. An agent, for example one steered by untrusted content it has read, sends a command that the mode should refuse or that a person should be asked about, written in a form the check does not recognise.
3. The check judges the text as typed and lets it pass.
4. The remote shell, terminal or PowerShell interprets the text and runs the forbidden command with the rights of the SSH account.

### Controls reported as holding

- restricted mode refused all of the subshell, brace-group and reserved-word lines in GHSA-c577-5jq9-pqq3, and all but one kind of the redirections in GHSA-j939-75j9-hm29, per those advisories.
- ssh_execute was not affected by the persistent-session flaw because it opens no interactive shell, per GHSA-m8j2-5c59-g666.
- The maintainers list fixed releases from 4.4.5 to 4.4.16 and advise limiting the rights of the SSH account; these were not independently tested and are not observed held controls.

## Related records

- Related record: [mcp-ssh-manager-backup-database-tool-command-injection-readonly-mode-bypass-cve-2026-129995](../mcp-ssh-manager-backup-database-tool-command-injection-readonly-mode-bypass-cve-2026-129995/README.md)
- Related record: [mcp-ssh-manager-ssh-sync-dash-path-read-as-rsync-option-runs-command-on-server-host-ghsa-m727-8qhq-9f7f](../mcp-ssh-manager-ssh-sync-dash-path-read-as-rsync-option-runs-command-on-server-host-ghsa-m727-8qhq-9f7f/README.md)
- Related record: [codewhale-exec-shell-readonly-classifier-auto-approves-exec-flags-cve-2026-83816](../codewhale-exec-shell-readonly-classifier-auto-approves-exec-flags-cve-2026-83816/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663](../ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663/README.md)
- Related record: [code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185](../code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185/README.md)
- Related record: [mcp-ssh-manager-ssh-deploy-sends-any-local-file-outside-allowed-transfer-folder-ghsa-w6p4-h278-pj6q](../mcp-ssh-manager-ssh-deploy-sends-any-local-file-outside-allowed-transfer-folder-ghsa-w6p4-h278-pj6q/README.md)
- Related record: [mcp-ssh-manager-ssh-download-overwrites-own-vault-hooks-config-removes-approval-runs-local-commands-ghsa-m2v5-gmvh-fr4g](../mcp-ssh-manager-ssh-download-overwrites-own-vault-hooks-config-removes-approval-runs-local-commands-ghsa-m2v5-gmvh-fr4g/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. Six bvisible/mcp-ssh-manager repository advisories published between 2026-12-02 and 2026-12-22 (five rated high and one medium, no CVE listed) concern the same control: the readonly and restricted security modes and the human approval for destructive commands, which decide whether a command sent by an agent may run on a server. In each of them the check read the command as typed, while the shell or terminal on the server ran something else. The case is in scope because MCP tool arguments reached actions that the server's declared mode is meant to refuse. The boundary is routed to Cn-2 (bypass of a mode or an approval) and Cn-1 (commands outside the server's permitted scope), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories, including those that describe a replay, do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–9.2** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. The mode and approval checks read each command and refuse the plain form, but they let nine alternative spellings through. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-fvqx-3723-q9wg): Summary; Impact, table
- **Reach:** Anyone. The advisory names prompt injection in content that the client reads as a way such a command could arrive. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-fvqx-3723-q9wg): Impact, first paragraph
- **Impact:** Full control. In the maintainers' replay, forbidden commands passed the checks and took effect in a real shell, including one that deleted a folder. [Source](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-fvqx-3723-q9wg): Impact, paragraph after the table
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [bvisible/mcp-ssh-manager repository security advisory GHSA-c577-5jq9-pqq3 — readonly mode let a command inside a subshell, a brace group or behind a reserved word run (published 2026-12-02)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-c577-5jq9-pqq3)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-m8j2-5c59-g666 — command in a persistent session rewritten after it has been checked (published 2026-12-08)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m8j2-5c59-g666)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-m78v-cj8x-vppq — modes and approval judge the text of a command, not what the shell makes of it (published 2026-12-08)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-m78v-cj8x-vppq)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-fvqx-3723-q9wg — nine more spellings read differently from the shell (published 2026-12-18)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-fvqx-3723-q9wg)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-j939-75j9-hm29 — readonly lets a redirection write a file outside /tmp (published 2026-12-19)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-j939-75j9-hm29)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-5cpg-vc9p-rf7p — second command passes the modes on a Windows server (published 2026-12-22)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-5cpg-vc9p-rf7p)
- [bvisible/mcp-ssh-manager documentation — Security Modes, at v4.4.15](https://github.com/bvisible/mcp-ssh-manager/blob/v4.4.15/docs/SECURITY_MODES.md)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-rfxw-26h6-7w42 — restricted-mode ALLOW_PATTERNS are compiled unanchored (published 2026-10-08; named only as a separate, earlier advisory on the same modes)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-rfxw-26h6-7w42)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-86xm-rv3h-r4f2 — a command can hide from the restricted-mode allowlist in a comment, a here-document, an ANSI-C quote or a parenthesis (published 2026-11-21; named only as a separate, earlier advisory on the same modes)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-86xm-rv3h-r4f2)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-4fp4-fggm-cf5c — a denied command can run when its name is written with quotes, a backslash, an unset variable or a line continuation (published 2026-11-25; named only as a separate, earlier advisory on the same modes)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-4fp4-fggm-cf5c)
- [bvisible/mcp-ssh-manager repository security advisory GHSA-hv62-w4vq-89rp — a command alias could be swapped during approval, and readonly and restricted modes did not gate ssh_tunnel_create (published 2026-12-07; named only as a separate advisory on the same modes)](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-hv62-w4vq-89rp)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
