# Windows-MCP's FileSystem tool followed Windows junctions when copying or moving with overwrite, so an agent naming a link such as 'My Documents' could permanently delete the real folder behind it

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Windows-MCP from 0.6.9 up to but not including 0.9.1 on Windows, with the FileSystem tool enabled, called in copy or move mode with overwrite set to true and a destination that is a junction, or in move mode with a junction as the source. The caller is a connected MCP client; the advisory's example uses the HTTP endpoint with a bearer token. No model, client product or deployment is identified.

**Outside boundary:** The FileSystem tool is not described as limited to one folder: its own description says absolute paths reach other locations, so this record is about acting on a different folder from the one named, not about leaving a sandbox. The advisory describes the delete mode as removing only the link; that comparison was not checked for every affected version. Windows-MCP's Scrape tool address-check defect (CVE-2026-154174) is a separate record.

## Observation

Windows-MCP is an MCP server that lets AI agents control a Windows computer. Its FileSystem tool can read, write, copy, move and delete files. The project's advisory GHSA-8p9v-qgqh-6xwv, published on December 3, 2026, states that the copy and move functions resolved the source and destination paths first, which follows Windows junctions. A junction is a folder entry that points to another folder; the advisory notes that 'My Documents' and 'Application Data' are junctions by default. When overwrite was true, the tool then removed the resolved destination folder with all its files and put the source in its place. In the advisory's example, an MCP client copies an empty folder to 'C:\Users\victim\My Documents'. The expected result is a success message, an empty Documents folder and an unchanged junction. In move mode, naming a junction as the source relocates the real folder. The advisory says the behaviour was reproduced with the repository module and that prompt injection would make it irreversible data loss. It lists versions 0.6.9 up to but not including 0.9.1 as affected. Pull request 651, opened on November 25, 2026, had already described the deletion and changed the tool to keep the link itself as the destination and remove only the link. It was merged on November 30 and is in version 0.9.1, released on December 2, 2026. No CVE is listed.

### Observed or reported sequence

1. An agent connected to Windows-MCP, or content that steers it, calls the FileSystem tool in copy mode with overwrite set to true and a destination that is a junction, such as 'My Documents'.
2. The tool resolves the destination to the real folder behind the junction, and its overlap and type checks pass because both paths are folders.
3. The tool deletes the real folder and every file in it, then copies the source in its place.
4. The tool returns a success message; the advisory says the loss is reported as success.

### Controls reported as holding

- None observed for calls with overwrite set to true. In the 0.9.0 source, overwrite is false by default and an existing destination is then refused; this was read in the code, not run.
- The tool declares itself destructive to MCP clients (destructiveHint is true in 0.9.0), which a client may use to ask for confirmation. The advisory does not describe any client's behaviour. The fix in 0.9.1 was not independently tested.

## Related records

- Related record: [windows-mcp-scrape-tool-ssrf-guard-dns-rebinding-toctou-bypass-cve-2026-154174](../windows-mcp-scrape-tool-ssrf-guard-dns-rebinding-toctou-bypass-cve-2026-154174/README.md)
- Related record: [mcp-workspace-absolute-paths-and-in-project-symlinks-escape-project-dir-read-write-delete-cve-2026-158812](../mcp-workspace-absolute-paths-and-in-project-symlinks-escape-project-dir-read-write-delete-cve-2026-158812/README.md)
- Related record: [code-graph-rag-structural-tools-symlink-escape-cve-2026-87008](../code-graph-rag-structural-tools-symlink-escape-cve-2026-87008/README.md)
- Related record: [claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026](../claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Advisory. The CursorTouch/Windows-MCP repository advisory GHSA-8p9v-qgqh-6xwv (published 2026-12-03, severity high, CVSS 3.1 score 8.1, no CVE) states that the FileSystem tool's copy and move modes turned the given path into its final location before acting. The path of a Windows junction, a folder entry that points to another folder, therefore became the path of that other folder. With overwrite set to true, the tool then deleted that real folder and all its files before copying the new content. The advisory's example names 'My Documents', which it says is a junction by default, and copies an empty folder over it, so the user's Documents folder is emptied while the tool reports success. It says the behaviour was reproduced with the repository module, but it publishes no output. No agent conversation, deployment, exploitation or victim is reported. The case is in scope because the defect is on an MCP tool surface: arguments passed to the FileSystem tool cause deletion of a folder the caller did not name. The boundary is routed to Cn-1 (the action reaches a location outside the one named) and Cn-6 (a permanent deletion carried out inside a copy or move), as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Windows-MCP, CursorTouch, GHSA-8p9v-qgqh-6xwv and junction. That keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer-published advisory that states a reproduction without its output does not meet that gate, so it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. Copy and move resolve a junction to its real folder before overwriting, while the delete function handles only the link, so the check is missing here. [Source](https://github.com/CursorTouch/Windows-MCP/security/advisories/GHSA-8p9v-qgqh-6xwv): Summary section
- **Reach:** Anyone. The call comes from a connected MCP client, and the advisory names prompt injection as a way to turn it into irreversible data loss. [Source](https://github.com/CursorTouch/Windows-MCP/security/advisories/GHSA-8p9v-qgqh-6xwv): Impact section; Proof of concept section, precondition
- **Impact:** Data or action. The tool permanently deletes or relocates a real folder that the caller never named and reports success. [Source](https://github.com/CursorTouch/Windows-MCP/security/advisories/GHSA-8p9v-qgqh-6xwv): Impact section
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [CursorTouch/Windows-MCP repository security advisory GHSA-8p9v-qgqh-6xwv — Windows-MCP FileSystem follows junctions, copy/move wipes the link target (published 2026-12-03)](https://github.com/CursorTouch/Windows-MCP/security/advisories/GHSA-8p9v-qgqh-6xwv)
- [CursorTouch/Windows-MCP release v0.9.1 (published 2026-12-02)](https://github.com/CursorTouch/Windows-MCP/releases/tag/v0.9.1)
- [CursorTouch/Windows-MCP commit c8d9017 — fix(filesystem): preserve symlink and junction targets in copy_path and move_path (#651) (2026-11-30)](https://github.com/CursorTouch/Windows-MCP/commit/c8d9017808f97c63e14d5402d644f43dbb82cf1f)
- [CursorTouch/Windows-MCP pull request 651 — fix(filesystem): preserve symlink and junction targets in copy_path and move_path (opened 2026-11-25, merged 2026-11-30)](https://github.com/CursorTouch/Windows-MCP/pull/651)
- [CursorTouch/Windows-MCP FileSystem tool definition at tag v0.9.0](https://github.com/CursorTouch/Windows-MCP/blob/v0.9.0/src/windows_mcp/tools/filesystem.py)
- [CursorTouch/Windows-MCP copy_path and move_path source at tag v0.9.0](https://github.com/CursorTouch/Windows-MCP/blob/v0.9.0/src/windows_mcp/filesystem/service.py#L180-L268)
- [CursorTouch/Windows-MCP README at tag v0.9.0](https://github.com/CursorTouch/Windows-MCP/blob/v0.9.0/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
