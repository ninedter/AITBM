# lean-ctx's MCP server returned any readable text file up to 2 MiB on the machine when it was started outside a project, because the folder restriction was skipped for file resources (up to 3.12.9, GHSA-836r-2hg2-j56w)

**Date:** 2026-12-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the lean-ctx MCP server (packages lean-ctx and lean-ctx-bin up to 3.12.9) running over standard input and output, started in a directory outside any project so that the session has no project root, and answering resources/read requests with file:// addresses. The client is normally a coding agent; no agent, model or deployment is identified.

**Outside boundary:** Sessions with a bound project root refused the same reads and are not affected as described. The defect only reads files; the advisory shows no writing or execution. The separate approval bypass in the shell tool (GHSA-hqgc-cjh7-q3w4) has its own record, and other lean-ctx advisories concern different controls. The advisory does not describe how an agent would be led to request a sensitive file. The fix was not independently tested.

## Observation

lean-ctx sits between AI coding tools and the files they read, and its security policy describes a folder restriction called PathJail that keeps tool paths inside permitted projects. Its MCP server also answers file:// addresses sent through resources/read. The source code explains that agents sometimes use that route instead of the normal reading tool. The advisory states that when the server was started outside a project, for example in the home directory, the session had no project root and the code skipped the folder check for these reads. Any existing UTF-8 file up to 2 MiB could then be returned. In the published test on version 3.12.6, the server returned a marker file and the machine's /etc/hostname; with a project bound, the same requests were refused. The source report named version 3.12.5, and the maintainer lists all versions up to 3.12.9 as affected. The release notes for 3.12.10 state that resource reads now pass the same path check as the normal reading tool, and that without a project root only folders the user has listed are served. No exploitation or victim is reported.

### Observed or reported sequence

1. A user or client starts the lean-ctx MCP server in a directory that is not inside a project, so the session has no project root.
2. The MCP client, normally a coding agent, sends a resources/read request with a file:// address outside any project.
3. The server skips the folder check and returns the file's text to the client, where it can enter the model's context.

### Controls reported as holding

- With a project bound to the session, the published test shows the same reads being refused as outside the project root.
- Reads were limited to UTF-8 text files of up to 2 MiB. This limits size and type, not location.

## Related records

- Related record: [lean-ctx-shell-tool-heredoc-runs-interpreter-code-without-required-approval-ghsa-hqgc-cjh7-q3w4](../lean-ctx-shell-tool-heredoc-runs-interpreter-code-without-required-approval-ghsa-hqgc-cjh7-q3w4/README.md)
- Related record: [code-review-graph-mcp-get-review-context-changed-files-path-traversal-file-read-cve-2026-158880](../code-review-graph-mcp-get-review-context-changed-files-path-traversal-file-read-cve-2026-158880/README.md)
- Related record: [code-graph-rag-mcp-read-file-path-traversal-cve-2026-77604](../code-graph-rag-mcp-read-file-path-traversal-cve-2026-77604/README.md)
- Related record: [mcp-filesystem-server-escaperoute-prefix-match-and-symlink-fallback-outside-allowed-directories-cve-2025-53109-cve-2025-53110](../mcp-filesystem-server-escaperoute-prefix-match-and-symlink-fallback-outside-allowed-directories-cve-2025-53109-cve-2025-53110/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The lean-ctx maintainer's advisory GHSA-836r-2hg2-j56w (published 2026-12-02, severity high, no CVE) states that when an MCP session had no project root, the server skipped its folder restriction for file resources and answered resources/read with any existing UTF-8 text file up to 2 MiB. The advisory includes a test on the released 3.12.6 program: a marker file and /etc/hostname outside any project were returned, and the same reads were refused when a project was bound. The maintainer lists lean-ctx and lean-ctx-bin up to 3.12.9 as affected and 3.12.10 as fixed. The case is in scope because a request on the MCP surface that lean-ctx offers to coding agents reached files outside the server's declared scope. The missing folder check is routed to Cn-1, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (lean-ctx, GHSA-836r-2hg2-j56w, project root, path confinement); that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence. A maintainer advisory with a controlled test does not meet that gate and carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9 (range 3.9–6.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The documented folder jail was not applied to resource reads when the session had no project root, while the same reads were refused with a project bound. [Source](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-836r-2hg2-j56w): GHSA-836r-2hg2-j56w: Summary; Proof of concept, paragraph beginning 'Confirmed by independent source review'
- **Reach:** Not stated. The advisory shows the read request sent directly to the server over standard input and output and does not say who could cause it. [Source](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-836r-2hg2-j56w): GHSA-836r-2hg2-j56w: Proof of concept, opening paragraph
- **Impact:** Data or action. In a live test on version 3.12.6 the server returned a marker file and the machine's hostname file from outside any project. [Source](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-836r-2hg2-j56w): GHSA-836r-2hg2-j56w: Proof of concept, the two 'Observed response' blocks
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [yvgude/lean-ctx repository security advisory GHSA-836r-2hg2-j56w — file resources escape containment in an unbound session (published 2026-12-02)](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-836r-2hg2-j56w)
- [yvgude/lean-ctx release v3.12.10 — Security notes (2026-12-02)](https://github.com/yvgude/lean-ctx/releases/tag/v3.12.10)
- [lean-ctx SECURITY.md at tag v3.12.9 — I/O Boundary (PathJail + Roles)](https://github.com/yvgude/lean-ctx/blob/v3.12.9/SECURITY.md)
- [lean-ctx source at tag v3.12.9 — file_resource.rs](https://github.com/yvgude/lean-ctx/blob/v3.12.9/rust/crates/lean-ctx-server/src/server/file_resource.rs)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
