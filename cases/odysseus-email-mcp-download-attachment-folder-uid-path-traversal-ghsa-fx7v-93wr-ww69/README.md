# Odysseus's built-in email MCP server used the folder and uid arguments of its download_attachment tool as path segments, so a tool call could write an email attachment outside the attachments directory

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Odysseus, a self-hosted AI workspace, with its built-in email MCP server enabled, in versions the maintainers list as 1.0.3 and earlier, where a caller of the download_attachment tool supplies the folder and uid arguments. The advisory does not say which principal supplies them. No deployment, organisation or model is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, CVSS score, reproduction run, exploitation or victim is stated. The advisory does not say how an attacker would influence the tool arguments, which files could be overwritten or whether code execution follows. The file name inside the attachment and other email tools are not assessed. The other Odysseus advisories published the same day are separate records or separate defects. The source was read, not run, and the fixed interim build is not independently tested.

## Observation

The odysseus-dev/odysseus repository security advisory GHSA-fx7v-93wr-ww69 (published 2026-12-16, severity medium, CWE-22 and CWE-73) states that the email MCP download_attachment tool did not strictly sanitize folder and uid path segments before writing attachments to disk, enabling path traversal. It lists versions up to and including 1.0.3 as affected, including main at commit 9d0d372, for deployments with the built-in email MCP server enabled, and 1.0.4-dev.s1, an interim development distribution, as patched. The project history shows the mechanism: before commit 3d91ad8 (dated 2026-10-06) the tool built its target directory for real mailboxes by joining the attachments folder with the raw folder and uid values, and that commit replaced it with a single directory name derived from a hash, with a code comment stating that the old form wrote outside the root. The source at commit 9d0d372, which the advisory names as affected, already contains the hashed form. The advisory does not explain this difference, and the fix commit it cites, 6b91d29, tightens a shared path-confinement helper without changing the email server file. The maintainers' workaround is to disable the email MCP server or run Odysseus in a restricted container file system.

### Observed or reported sequence

1. An Odysseus deployment runs the built-in email MCP server, whose download_attachment tool accepts a message uid, an attachment index and a folder name.
2. A tool call supplies a folder or uid value that contains path separators or parent-directory segments; the advisory does not say who supplies it.
3. The tool uses the value as a path segment and writes the attachment's content outside the attachments directory.

### Controls reported as holding

- None observed. The source from commit 3d91ad8 onward derives the directory from a hash and checks that it stays inside the attachments root, and the maintainers list 1.0.4-dev.s1 as patched; neither was independently tested.

## Related records

- Related record: [mcp-atlassian-upload-attachment-cwd-path-guard-arbitrary-file-read-cve-2026-124503](../mcp-atlassian-upload-attachment-cwd-path-guard-arbitrary-file-read-cve-2026-124503/README.md)
- Related record: [zyrabit-platform-import-to-vault-mcp-tool-path-traversal-cve-2026-130154](../zyrabit-platform-import-to-vault-mcp-tool-path-traversal-cve-2026-130154/README.md)
- Related record: [odysseus-scheduled-email-summary-task-reads-other-users-mailboxes-ghsa-rwr2-2pr4-p5hg](../odysseus-scheduled-email-summary-task-reads-other-users-mailboxes-ghsa-rwr2-2pr4-p5hg/README.md)
- Related record: [odysseus-serve-command-allowlist-find-exec-injection-agent-run-host-commands-ghsa-67g9-qrjx-6pcf](../odysseus-serve-command-allowlist-find-exec-injection-agent-run-host-commands-ghsa-67g9-qrjx-6pcf/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The odysseus-dev/odysseus repository advisory GHSA-fx7v-93wr-ww69 (published 2026-12-16, severity medium, CWE-22 and CWE-73, no CVE listed) states that the download_attachment tool of the built-in email MCP server did not strictly sanitize the folder and uid path segments before writing attachments to disk, which enabled path traversal; its title calls the result an arbitrary file write. The case is in scope because the tool's own arguments, supplied by the caller of an MCP server, reach a file write outside the directory meant for attachments. The advisory and the project source do not fully agree on versions: the advisory lists every version up to 1.0.3, including main at commit 9d0d372, while the source at that commit already derives the directory from a hash of those values, a change dated 2026-10-06; the raw path is visible in the source before that change. The record keeps the maintainers' affected range and states the difference. The missing file-system boundary on tool arguments is routed to Cn-1, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 4.1–7.2 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The download_attachment tool used the folder and uid values as path segments without strict sanitizing, so writes could leave the attachments directory. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-fx7v-93wr-ww69): Summary
- **Reach:** Not stated. The advisory names the folder and uid arguments but does not say who could supply them or what access that needs. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-fx7v-93wr-ww69): Summary and Affected Configurations and Versions
- **Impact:** Data or action. The advisory describes an arbitrary file write: an email attachment can be saved outside the intended directory; no run is published. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-fx7v-93wr-ww69): Advisory title and Summary
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [odysseus-dev/odysseus repository security advisory GHSA-fx7v-93wr-ww69 — Path traversal / arbitrary file write in email download_attachment (folder/uid args) (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-fx7v-93wr-ww69)
- [odysseus-dev/odysseus commit 3d91ad8 — fix(security): harden Python service boundaries (2026-10-06), which replaced the raw folder and uid path](https://github.com/odysseus-dev/odysseus/commit/3d91ad82cb061eef76427bcb9a054bfada399688)
- [odysseus-dev/odysseus commit 6b91d29 — fix(security): close residual error exposure, ReDoS, SHA-1, and confinement gaps (the fix commit the advisory lists)](https://github.com/odysseus-dev/odysseus/commit/6b91d29ab25555d1a05090061691df688e76f887)
- [odysseus-dev/odysseus mcp_servers/email_server.py at commit 9d0d372, the affected main commit the advisory names (_attachment_dir and the download_attachment tool)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/mcp_servers/email_server.py)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
