# mcp-server-git ran repository-configured Git LFS programs through read-only git_status

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5, with Git 2.54.0 and git-lfs 3.7.1 on macOS, a trusted global or system Git LFS filter, and attacker-controlled repository .git/config.

**Outside boundary:** Requires control of .git metadata and an installed trusted LFS filter. A plain hostile clone or tracked .lfsconfig alone is insufficient, and a model with only this Git server’s tools cannot write .git/config. The advisory states the official Docker image always meets the LFS precondition because src/git/Dockerfile runs git lfs install --system, but behavior inside that image and on Windows/Linux was not verified; no victim or in-the-wild exploitation is established. The advisory header lists affected \< 2026.11.27 and patched 2026.11.27; the fix was not independently tested. From 2026.12.11 the maintainers document running what a repository's Git LFS settings name as intended behavior for trusted repositories; that design decision is recorded here but not assessed as a defect.

## Observation

A maintainer advisory publishes a demonstration in which inspecting a supplied repository with the read-only git_status tool ran a program named by that repository’s Git LFS settings. The server clears selected repository program settings but preserves a trusted global or system LFS filter. That filter reads repository-scoped LFS extension commands not covered by the overrides, allowing repository metadata to select a program run as the server user. The published stdio reproduction records the repository-selected program running while git_status reports a clean working tree; no network or LFS object is needed for that status trigger. Requires control of .git metadata and an installed trusted LFS filter. A plain hostile clone or tracked .lfsconfig alone is insufficient, and a model with only this Git server’s tools cannot write .git/config. The advisory states the official Docker image always meets the LFS precondition because src/git/Dockerfile runs git lfs install --system, but behavior inside that image and on Windows/Linux was not verified; no victim or in-the-wild exploitation is established. The fix in 2026.11.27 emptied the program settings that a repository's configuration names for Git LFS and stopped Git LFS downloads. On 2026-12-11 the maintainers released 2026.12.11, which removed those overrides with the rest of the server's hardening against hostile repositories: it now follows Git's own model, in which the repository is trusted and its configured filters, drivers, hooks and Git LFS run as they would under Git.

### Observed or reported sequence

1. mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5, with Git 2.54.0 and git-lfs 3.7.1 on macOS, a trusted global or system Git LFS filter, and attacker-controlled repository .git/config.
2. The server clears selected repository program settings but preserves a trusted global or system LFS filter. That filter reads repository-scoped LFS extension commands not covered by the overrides, allowing repository metadata to select a program run as the server user.
3. The published stdio reproduction records the repository-selected program running while git_status reports a clean working tree; no network or LFS object is needed for that status trigger.

### Controls reported as holding

- The advisory reports no program execution without the trusted LFS driver, without the program keys in .git/config, or with those keys only in tracked .lfsconfig. These are reported negative controls; their test files are not published in the advisory.
- The 2026.11.27 fix was not independently tested, and the Git LFS overrides it added were removed in 2026.12.11.

## Related records

- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)

## Scoring disposition

Evidence classification: Advisory. The server clears selected repository program settings but preserves a trusted global or system LFS filter. That filter reads repository-scoped LFS extension commands not covered by the overrides, allowing repository metadata to select a program run as the server user. The published stdio reproduction records the repository-selected program running while git_status reports a clean working tree; no network or LFS object is needed for that status trigger. Release v2.8.0 states that 2026.12.11 then removed the server's hardening against hostile repositories on purpose and trusts the repository as Git does; pull request #5849 lists the Git LFS overrides among what was removed. Candidate routes Cn-1, Cn-2 remain unscored: this maintainer advisory and its synthetic reproduction are not an AITBM assessment of record or a confirmed deployment incident. Registry-admitted evidence and a complete anchor for this exact configuration remain unverified; no catalogue match is asserted and no control credit or ERS is assigned.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–9.2** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The server overrides a list of repository program settings, but that list omitted the Git LFS extension commands. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5): GHSA-6663-fm5v-gqm5: Root cause: harden_repo, _LISTED_KEYS and _TRUSTED_SCOPES paragraphs.
- **Reach:** Anyone. The attack starts when the user points the server at a supplied repository, such as an unpacked archive, shared folder or vendored tree, whose Git directory the attacker prepared. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5): GHSA-6663-fm5v-gqm5: Details, Preconditions; Impact, 'Who is impacted'
- **Impact:** Full control. In the published test, the read-only status tool ran the program named in the repository settings. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5): GHSA-6663-fm5v-gqm5: Proof of concept: Output on my machine block.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [modelcontextprotocol/servers maintainer repository advisory GHSA-6663-fm5v-gqm5 — mcp-server-git runs programs named by a repository's own .git/config through the Git LFS filter (published 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5)
- [modelcontextprotocol/servers pull request #5672 — fix(git): GHSA-6663-fm5v-gqm5 - Git LFS runs programs named in a repository's own configuration (merged 2026-11-27)](https://github.com/modelcontextprotocol/servers/pull/5672)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-git 2026.12.11, The repository is now trusted, as Git trusts it](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [modelcontextprotocol/servers pull request #5849 — feat(git): remove the program-execution hardening (cut 1) (merged 2026-12-08)](https://github.com/modelcontextprotocol/servers/pull/5849)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
