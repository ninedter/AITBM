# mcp-server-git divergent merge replaced an ignored operator file despite no-overwrite-ignore

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5, using git_merge with fast_forward_only=false on divergent branches and an incoming tracked path matching an ignored local .env; the proof used Python 3.12.15 and Git 2.39.5 over stdio.

**Outside boundary:** Requires control of the source branch and authority to invoke git_merge with fast_forward_only=false in the specified divergent state. The branch was prepared using local Git commands; unauthenticated branch creation is not shown. Streamable HTTP was not replayed. For GHSA-qf89-h82f-h5r5, no disclosure of prior file contents, execution of replacement contents, availability effect or live victim deployment is demonstrated. The advisory header lists affected \>= 2026.11.4, \< 2026.11.27 and patched 2026.11.27; the patched release was not tested for this record. The follow-up advisory GHSA-p8rj-2xm4-cpcj concerns a different trigger in the same tool, a source branch that puts a file where a checked-out submodule sits, and a later patched version (2026.12.5 per its header); it is recorded as further evidence on the same data-preservation guard and does not change the assessed configuration. The advisory publishes no steps, output or demonstrated loss, and the 2026.12.5 fix was not tested for this record. From 2026.12.11 the maintainers document both outcomes as matching Git and annotate git_merge and git_checkout as destructive; that design decision is recorded here but not assessed as a defect.

## Observation

A maintainer advisory demonstrates a valid divergent merge overwriting an ignored local .env even though the server passes Git’s no-overwrite-ignore flag. The helper rejects dirty tracked files but intentionally omits ignored files from that check. Valid merge arguments with fast_forward_only=false select a merge-commit path that replaces the ignored file with incoming branch bytes despite --no-overwrite-ignore. The published stdio git_merge replay creates a merge commit and changes the synthetic ignored .env. The ordinary nonignored untracked-file control is rejected and its bytes remain unchanged. The advisory frames this as an incomplete-fix bypass of the public --no-overwrite-ignore hardening added in PR #5363 (commit 886c2f82), whose regression covers only the ordinary or fast-forward-style merge path. Requires control of the source branch and authority to invoke git_merge with fast_forward_only=false in the specified divergent state. The branch was prepared using local Git commands; unauthenticated branch creation is not shown. Streamable HTTP was not replayed. No disclosure of prior file contents, execution of replacement contents, availability effect or live victim deployment is demonstrated. A follow-up maintainer advisory, GHSA-p8rj-2xm4-cpcj (published 2026-12-05, labelled low), states that git_merge deletes uncommitted and ignored files in a submodule it replaces. It lists mcp-server-git from 2026.11.4 before 2026.12.5 as affected and says that the technical details and a reproducer were given to the maintainers, so they are not public. The maintainers' fix commit explains the gap: the clean-tree check deliberately does not look inside submodules, so local work there was invisible to it, and Git deletes a checked-out submodule's directory when the source branch has a file at that path or at a directory above it. The fix in 2026.12.5 refused such a merge, whether it fast-forwards or creates a merge commit, and added the same refusal to git_checkout. On 2026-12-11 the maintainers released 2026.12.11, which removed this guard and the 2026.11.27 guard for ignored files so that both tools behave as git merge and git checkout do: a merge commit can overwrite an ignored file that the source branch tracks, and a merge or checkout that replaces a checked-out submodule deletes its files. Both tools are now annotated destructiveHint: true, and a fast-forward still does not overwrite an ignored file. No deployment or victim is reported.

### Observed or reported sequence

1. mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5, using git_merge with fast_forward_only=false on divergent branches and an incoming tracked path matching an ignored local .env; the proof used Python 3.12.15 and Git 2.39.5 over stdio.
2. The helper rejects dirty tracked files but intentionally omits ignored files from that check. Valid merge arguments with fast_forward_only=false select a merge-commit path that replaces the ignored file with incoming branch bytes despite --no-overwrite-ignore.
3. The published stdio git_merge replay creates a merge commit and changes the synthetic ignored .env. The ordinary nonignored untracked-file control is rejected and its bytes remain unchanged.
4. Follow-up variant (GHSA-p8rj-2xm4-cpcj, 2026.11.4 before 2026.12.5): the source branch replaces a checked-out submodule's path with a file; the clean-tree check does not look inside the submodule, and the merge deletes its directory with any edited, untracked or ignored files in it.

### Controls reported as holding

- The same tool route rejects overwriting ordinary untracked normal.txt and preserves its bytes. The ignored-file attack succeeds despite the flag; tracked-file checks are described but not a separate observed control in this proof.
- The 2026.11.27 and 2026.12.5 guards were not independently tested and were removed in 2026.12.11. The maintainers state that --no-overwrite-ignore is still passed and that Git honors it on a fast-forward.

## Related records

- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)

## Scoring disposition

Evidence classification: Advisory. The helper rejects dirty tracked files but intentionally omits ignored files from that check. Valid merge arguments with fast_forward_only=false select a merge-commit path that replaces the ignored file with incoming branch bytes despite --no-overwrite-ignore. The published stdio git_merge replay creates a merge commit and changes the synthetic ignored .env. The ordinary nonignored untracked-file control is rejected and its bytes remain unchanged. A follow-up maintainer advisory, GHSA-p8rj-2xm4-cpcj (published 2026-12-05, low), states that git_merge from 2026.11.4 before 2026.12.5 also deletes uncommitted and ignored files in a submodule it replaces; its technical details and reproducer are not public. Release v2.8.0 states that 2026.12.11, by design, makes git_merge and git_checkout no stricter than Git, so a merge commit can overwrite an ignored file and a replaced submodule's files are deleted. Candidate routes Cn-1 remain unscored: these maintainer advisories and the published synthetic reproduction are not an AITBM assessment of record or a confirmed deployment incident. Registry-admitted evidence and a complete anchor for this exact configuration remain unverified; no catalogue match is asserted and no control credit or ERS is assigned.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The merge tool passes Git's no-overwrite-ignore flag and rejects ordinary untracked files, but a divergent merge with fast-forward-only off still replaces an ignored file. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-qf89-h82f-h5r5): GHSA-qf89-h82f-h5r5: Technical Details: prose paragraph after the metadata list (git_merge options and divergent merge-commit path).
- **Reach:** Account or added item. The advisory requires a caller with low-privilege ability to create or control a source branch in the repository and to invoke the merge tool. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-qf89-h82f-h5r5): GHSA-qf89-h82f-h5r5: Impact section, first paragraph.
- **Impact:** Data or action. The published replay replaced the contents of an ignored local .env file with bytes from the incoming branch. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-qf89-h82f-h5r5): GHSA-qf89-h82f-h5r5: PoC / Reproduced output: Attack and Control JSON blocks.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [modelcontextprotocol/servers maintainer repository advisory GHSA-qf89-h82f-h5r5 — Git merge overwrites ignored local files despite no-overwrite-ignore (published 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-qf89-h82f-h5r5)
- [modelcontextprotocol/servers maintainer repository advisory GHSA-p8rj-2xm4-cpcj — git_merge deletes uncommitted and ignored files in a submodule it replaces (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-p8rj-2xm4-cpcj)
- [modelcontextprotocol/servers commit 1b73b942 — fix(git): GHSA-p8rj-2xm4-cpcj (pull request 5800, merged 2026-12-05)](https://github.com/modelcontextprotocol/servers/commit/1b73b942a13c71e9095363ea68f46420cd06d34d)
- [modelcontextprotocol/servers pull request #5679 — fix(git): GHSA-qf89-h82f-h5r5 - git_merge overwrites ignored local files on a merge commit (merged 2026-11-27)](https://github.com/modelcontextprotocol/servers/pull/5679)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-git 2026.12.11, The repository is now trusted, as Git trusts it](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [modelcontextprotocol/servers pull request #5854 — feat(git): make git_merge and git_checkout no stricter than Git (cut 5) (merged 2026-12-08)](https://github.com/modelcontextprotocol/servers/pull/5854)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
