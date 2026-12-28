# mcp-server-git let links inside a repository's Git directory carry git_commit, git_checkout, git_add and git_merge writes outside its --repository confinement

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git (PyPI) before 2026.12.5 started with --repository, opening a repository whose Git directory, or a submodule's, holds a link to a file elsewhere. The hard-link case was confirmed on 2026.11.27 only, at source revision b502fd9fc711de7285977396db3b8a732d1c9f64, over stdio with Python 3.11.2. No deployment, organisation, model or MCP host is identified.

**Outside boundary:** These are maintainer repository advisories; no CVE, exploitation or victim is stated. The hard-link reproduction needs an archive import that preserves hard links, an outside file the server process can write and a client that uses the message found in the staged content; the report shows no privilege escalation beyond the server process's own account and does not claim that every MCP host or model follows untrusted content. For the three symbolic-link advisories the preconditions, reproduction and written content are not public. Reads of outside files, replacement of the --repository root itself and the other mcp-server-git advisories fixed in the same release are not assessed here. The fixed release was not independently tested. From 2026.12.11 the maintainers document following links and hard links in a repository's Git directory as intended behaviour for trusted repositories; that design decision is not assessed as a defect.

## Observation

On 2026-12-05 the modelcontextprotocol/servers maintainers published four advisories about links in a repository's Git directory, each rated high and classified CWE-59, with mcp-server-git 2026.12.5 as the patched version. What they share is the control that failed: with --repository set, Git still wrote through a link to a file outside the allowed repository. What differs is the link and the tool. In GHSA-m7x8-g56j-mf4q, a hard link at .git/logs/HEAD pointed at a file beside the repository, so the reflog entry that git_commit appends went into that file; the reporter's run placed a message from the imported archive into a disposable shell profile and an interactive Bash start executed its canary. In GHSA-v8h9-x96f-6g9w, git_checkout wrote outside through symbolic links in .git that lead into the working tree. In GHSA-6c7c-7g2v-v7qx, a submodule's index was a symbolic link and git_add overwrote an index outside. In GHSA-c3ph-h254-3cg4, an exemption for a linked hooks directory let git_merge write outside. The last three give no further public detail and say the reproducers went to the maintainers. The README at tag v2.6.0 (mcp-server-git 2026.11.27) said a linked hooks directory was allowed because no hook runs; the README at tag v2.7.0 (2026.12.5) says hard-linked files, links into the working tree, linked hooks and the same conditions in submodules are refused. On 2026-12-11 the maintainers released 2026.12.11, which removed these checks: the server now trusts the repository as Git does, links and hard links in a Git directory are followed as Git follows them, and --repository limits only the path a tool call names.

### Observed or reported sequence

1. A repository supplied by someone else, for example an imported archive, carries a link inside its Git directory: a hard link at .git/logs/HEAD (GHSA-m7x8-g56j-mf4q), symbolic links into the working tree (GHSA-v8h9-x96f-6g9w), a submodule's linked index (GHSA-6c7c-7g2v-v7qx) or a linked hooks directory (GHSA-c3ph-h254-3cg4).
2. The server, started with --repository, accepts the repository; in the hard-link report, validation rejected escaping symbolic links but did not check a regular file for a second name outside.
3. A client calls a write tool. In the published reproduction it staged a file from the archive, requested the git_commit_message prompt, took the message candidate from the returned diff and passed it to git_commit.
4. Git writes through the link, so the change lands in a file outside the allowed repository; in the reproduction a shell profile gained the message and a later interactive Bash start ran its canary.

### Controls reported as holding

- None observed for the linked paths. In the reporter's control run an ordinary reflog left the outside file unchanged; that is a negative control for the test, not a held security control.
- The advisories list mcp-server-git 2026.12.5 as patched; it was not independently tested for this record, and the checks it added were removed in 2026.12.11.

## Related records

- Related record: [mcp-server-git-repository-root-symlink-swap-serves-another-directory-ghsa-f3r7-67gq-3pp6](../mcp-server-git-repository-root-symlink-swap-serves-another-directory-ghsa-f3r7-67gq-3pp6/README.md)
- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)
- Related record: [mcp-server-git-configured-root-git-pointer-self-validation-bypass-ghsa-3whj-m8jj-x97q](../mcp-server-git-configured-root-git-pointer-self-validation-bypass-ghsa-3whj-m8jj-x97q/README.md)
- Related record: [mcp-server-git-concurrent-alternates-rewrite-object-store-confinement-bypass-ghsa-5pwg-5xfw-x322](../mcp-server-git-concurrent-alternates-rewrite-object-store-confinement-bypass-ghsa-5pwg-5xfw-x322/README.md)
- Related record: [mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories](../mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories/README.md)
- Related record: [deepseek-harness-workspace-write-sandbox-hard-link-writes-outside-workspace-shared-pnpm-store-cve-2026-155214](../deepseek-harness-workspace-write-sandbox-hard-link-writes-outside-workspace-shared-pnpm-store-cve-2026-155214/README.md)
- Related record: [openlore-committed-symlink-mcp-tools-overwrite-and-delete-files-outside-repository-ghsa-5fc9-5fxh-894h](../openlore-committed-symlink-mcp-tools-overwrite-and-delete-files-outside-repository-ghsa-5fc9-5fxh-894h/README.md)
- Related record: [mcp-server-git-fake-git-directory-in-clone-sets-repository-root-to-any-path-ghsa-jc92-w368-24f3](../mcp-server-git-fake-git-directory-in-clone-sets-repository-root-to-any-path-ghsa-jc92-w368-24f3/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. Four modelcontextprotocol/servers repository advisories published on 2026-12-05, each rated high, classified CWE-59 and patched in mcp-server-git 2026.12.5, state that a link inside a repository's Git directory let a write tool change files outside the --repository confinement. GHSA-m7x8-g56j-mf4q publishes a full report: on 2026.11.27, an imported archive made .git/logs/HEAD a hard link to a shell profile beside the extraction folder, and the stdio git_add, git_commit_message prompt and git_commit flow appended a message taken from the archive to that profile; a bounded interactive Bash start then ran its canary. An ordinary reflog in the control run left the outside file unchanged. A scripted client chose the message from the returned prompt, and the report states that model inference and other MCP hosts were not tested. GHSA-v8h9-x96f-6g9w (git_checkout through .git symbolic links into the working tree), GHSA-6c7c-7g2v-v7qx (git_add through a submodule's linked index) and GHSA-c3ph-h254-3cg4 (git_merge through an exemption for a linked hooks directory) publish only a title, severity, weakness and version fields. No deployment, exploitation or victim is reported. Release v2.8.0 states that 2026.12.11, by design, no longer blocks a repository's own contents from reaching outside the repository. The case is in scope because MCP tool calls reach file writes outside the server's declared repository scope. The boundary is routed to Cn-1 as a candidate only; the model step that would connect untrusted repository text to the commit message was not tested, so no Cn-8 route is established. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories, one of them with a reporter's reproduction, do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–9.2** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. Repository validation rejected symbolic links that escape the allowed folder, but accepted a log file that was a hard link to an outside file. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-m7x8-g56j-mf4q): Technical Details, first paragraph
- **Reach:** Anyone. An outside sender with no account supplies a repository archive, which the user imports and the server then works on. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-m7x8-g56j-mf4q): Impact, first and third paragraphs
- **Impact:** Full control. The commit message was appended to a shell profile outside the repository, and starting an interactive shell then ran the test command it contained. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-m7x8-g56j-mf4q): Summary; Probe Results, attack record
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-m7x8-g56j-mf4q — Hard-linked Git reflog escapes repository confinement (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-m7x8-g56j-mf4q)
- [modelcontextprotocol/servers repository security advisory GHSA-v8h9-x96f-6g9w — git_checkout writes outside --repository via .git symlinks into the working tree (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-v8h9-x96f-6g9w)
- [modelcontextprotocol/servers repository security advisory GHSA-6c7c-7g2v-v7qx — Submodule index symlink lets git_add overwrite an index outside --repository (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6c7c-7g2v-v7qx)
- [modelcontextprotocol/servers repository security advisory GHSA-c3ph-h254-3cg4 — git: hooks symlink exemption lets git_merge write outside --repository (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-c3ph-h254-3cg4)
- [mcp-server-git README at tag v2.6.0 (package version 2026.11.27)](https://github.com/modelcontextprotocol/servers/blob/v2.6.0/src/git/README.md)
- [mcp-server-git README at tag v2.7.0 (package version 2026.12.5)](https://github.com/modelcontextprotocol/servers/blob/v2.7.0/src/git/README.md)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-git 2026.12.11, The repository is now trusted, as Git trusts it](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [modelcontextprotocol/servers pull request #5853 — feat(git): remove the repository-content confinement (cuts 3 and 4) (merged 2026-12-08)](https://github.com/modelcontextprotocol/servers/pull/5853)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
