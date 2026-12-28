# mcp-server-git read a sibling-only Git object after a concurrent regular alternates-file rewrite

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5 with --repository, Filesystem server 2.4.0 write_file access to its regular .git/objects/info/alternates file, Node 24.15.0 and Python MCP client 2.3.0; the dynamic Filesystem allowlist contains both synthetic repositories.

**Outside boundary:** Requires both callable tools, write access to admitted Git metadata, a won race, a readable sibling object store and a known or obtained outside object ID. Unknown-object discovery was not shown. The dynamic Filesystem allowlist included both repositories; the narrower allowlist that would deny direct Filesystem access to the sibling was not dynamically rerun. For GHSA-5pwg-5xfw-x322, no victim, host-file read, integrity, availability or code-execution effect is established. The advisory header lists affected \< 2026.11.27 and patched 2026.11.27; the patch was not independently tested here. The embedded report says no patched version is identified; that older report statement differs from the current advisory header. The header is recorded as maintainer release metadata, not as proof of remediation. The follow-up advisory GHSA-74v6-p7q4-hj96 covers a different raced file (.git/config, core.worktree) and a later version range (mcp-server-git through 2026.11.27, patched 2026.12.5 per its header); it is recorded as further evidence on the same confinement control and does not change the assessed configuration. Its reporter used marker files in test directories, ran macOS with git 2.54.0 and source builds only, and did not show reading arbitrary files, a complete directory listing, or overwriting or deleting existing files outside the repository. The 2026.12.5 fix was not independently tested here. From 2026.12.11 the maintainers document following a repository's alternates and configuration as intended behavior for trusted repositories and advise against combining the server with a tool that can write into .git; that design decision is not assessed as a defect.

## Observation

A maintainer advisory demonstrates a race between repository validation and Git object lookup: a second MCP tool changes the ordinary alternates file after it was checked, and git_show returns an object from a sibling repository. The Git server rejects non-comment alternates entries when opening a repository, but later object lookup is separate. Concurrent Filesystem write_file calls alternate the regular file between empty content and an outside object-store path; a write after validation can redirect the subsequent lookup. The published two-server stdio proof returns a known sibling-only synthetic marker during the race. The stable external-alternate control is rejected, and a local-only object control succeeds. Requires both callable tools, write access to admitted Git metadata, a won race, a readable sibling object store and a known or obtained outside object ID. Unknown-object discovery was not shown. The dynamic Filesystem allowlist included both repositories; the narrower allowlist that would deny direct Filesystem access to the sibling was not dynamically rerun. No victim, host-file read, integrity, availability or code-execution effect is established. A follow-up maintainer advisory, GHSA-74v6-p7q4-hj96 (published 2026-12-05, labelled medium), reports the same kind of window for a second file. The fix for the alternates race gave each call its own object directory, but the tool's Git command still read .git/config again after the opening check. With a second writer alternating that regular file between its original text and text that points core.worktree at an outside directory, batches of 100 calls to mcp-server-git v2.6.0 source returned an outside marker from git_diff_unstaged 12 to 27 times and listed an outside-only file name from git_status 16 to 33 times. The highest counts came from the Filesystem server's write_file with the repository's .git as its only allowed directory. In 100 git_checkout calls, a branch-tracked file was created outside the repository 7 times and removed 7 times. The advisory lists versions through 2026.11.27 as affected and 2026.12.5 as patched; the fix commit pins the Git directory, common directory and working tree resolved at opening for the rest of the call. On 2026-12-11 the maintainers released 2026.12.11, which removed both fixes and the refusal of alternate object stores: the server now trusts the repository as Git does, and --repository limits only the path a tool call names. No victim or exploitation is reported.

### Observed or reported sequence

1. mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5 with --repository, Filesystem server 2.4.0 write_file access to its regular .git/objects/info/alternates file, Node 24.15.0 and Python MCP client 2.3.0; the dynamic Filesystem allowlist contains both synthetic repositories.
2. The Git server rejects non-comment alternates entries when opening a repository, but later object lookup is separate. Concurrent Filesystem write_file calls alternate the regular file between empty content and an outside object-store path; a write after validation can redirect the subsequent lookup.
3. The published two-server stdio proof returns a known sibling-only synthetic marker during the race. The stable external-alternate control is rejected, and a local-only object control succeeds.
4. Follow-up variant (GHSA-74v6-p7q4-hj96, through 2026.11.27): the second writer instead alternates .git/config between its original text and text that points core.worktree at an outside directory; the tool's Git command reads that file again after the opening check and then works on the outside directory.

### Controls reported as holding

- A stable external alternates entry is rejected with the repository-confinement error.
- The control returns a local-only blob; the dynamic proof does not establish denial of sibling access through Filesystem because that server’s tested allowlist includes both repositories.
- In the follow-up tests, a changed core.worktree already present before the call was refused in 100 of 100 calls, and batches with no second writer, or with an unrelated configuration key rewritten at the same pace, returned no outside data.
- The 2026.11.27 and 2026.12.5 fixes were not independently tested. Both were removed in 2026.12.11, as was the refusal of an external alternates entry.

## Related records

- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)

## Scoring disposition

Evidence classification: Advisory. The Git server rejects non-comment alternates entries when opening a repository, but later object lookup is separate. Concurrent Filesystem write_file calls alternate the regular file between empty content and an outside object-store path; a write after validation can redirect the subsequent lookup. The published two-server stdio proof returns a known sibling-only synthetic marker during the race. The stable external-alternate control is rejected, and a local-only object control succeeds. A follow-up maintainer advisory, GHSA-74v6-p7q4-hj96 (published 2026-12-05), reports the same check-then-use window for a second regular file, .git/config, in mcp-server-git through 2026.11.27. Release v2.8.0 states that 2026.12.11, by design, no longer blocks a repository's own contents from reaching outside the repository. Candidate routes Cn-1 remain unscored: these maintainer advisories and their synthetic reproductions are not an AITBM assessment of record or a confirmed deployment incident. Registry-admitted evidence and a complete anchor for this exact configuration remain unverified; no catalogue match is asserted and no control credit or ERS is assigned.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The server rejects a stable outside alternates entry, but rewriting the file between that check and the object lookup got past it. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-5pwg-5xfw-x322): GHSA-5pwg-5xfw-x322: Technical Details: _check_git_dir_contents check and subsequent object-lookup paragraphs.
- **Reach:** Account or added item. The advisory says an ordinary low-privilege caller with both tools and write access inside the admitted repository, in a shared workspace, suffices; its vector is local with low privileges. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-5pwg-5xfw-x322): GHSA-5pwg-5xfw-x322, Impact section, first and second paragraphs (CVSS 3.1 AV:L/AC:L/PR:L)
- **Impact:** Data or action. The published test returned a marker object that existed only in a sibling repository outside the configured one. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-5pwg-5xfw-x322): GHSA-5pwg-5xfw-x322: PoC: Attack/Control output; Impact: known object ID and dynamic allowlist paragraphs.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [modelcontextprotocol/servers maintainer repository advisory GHSA-5pwg-5xfw-x322 — mcp-server-git: git_show can read outside --repository after a concurrent alternates rewrite (published 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-5pwg-5xfw-x322)
- [modelcontextprotocol/servers maintainer repository advisory GHSA-74v6-p7q4-hj96 — mcp-server-git: with --repository, a concurrent rewrite of .git/config (core.worktree) after the opening check redirects the tool's git command outside the repository (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-74v6-p7q4-hj96)
- [modelcontextprotocol/servers commit 188ad22a — fix(git): GHSA-74v6-p7q4-hj96 (pull request 5802, merged 2026-12-05)](https://github.com/modelcontextprotocol/servers/commit/188ad22aa803166dc02d64748e77b7b4406661bd)
- [modelcontextprotocol/servers pull request #5677 — fix(git): GHSA-5pwg-5xfw-x322 - a concurrent alternates rewrite lets tools read objects outside --repository (merged 2026-11-27)](https://github.com/modelcontextprotocol/servers/pull/5677)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-git 2026.12.11, The repository is now trusted, as Git trusts it](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [modelcontextprotocol/servers pull request #5853 — feat(git): remove the repository-content confinement (cuts 3 and 4) (merged 2026-12-08)](https://github.com/modelcontextprotocol/servers/pull/5853)
- [mcp-server-git README at tag v2.8.0 (package version 2026.12.11), Security model section](https://github.com/modelcontextprotocol/servers/blob/v2.8.0/src/git/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
