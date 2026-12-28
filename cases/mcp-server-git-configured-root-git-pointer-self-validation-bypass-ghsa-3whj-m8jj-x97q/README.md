# mcp-server-git self-accepted a configured-root .git pointer and disclosed outside committed content

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5, with --repository naming a root whose regular .git file points to a separate readable repository; the proof used Python 3.11.2 and GitPython 3.2.1.

**Outside boundary:** Requires supplying the configured root’s .git pointer, invoking the tool and server-account access to the separate repository. Only committed-data disclosure is demonstrated; arbitrary host-file reads, writes, code execution and availability impact are not demonstrated. No version sweep or test of the released 2026.11.27 package is published; the published stdio run is the Inspector CLI call in pull request #5673, made on the unfixed branch and the fix branch. The advisory header lists affected \< 2026.11.27 and patched 2026.11.27; the released fix was not independently tested. The embedded report says no patched version is identified; that older report statement differs from the current advisory header. The header is recorded as maintainer release metadata, not as proof of remediation. From 2026.12.11 the maintainers document following a repository's .git file to a Git directory elsewhere as intended behavior for trusted repositories; that design decision is not assessed as a defect.

## Observation

A maintainer advisory shows the configured repository root validating its own redirected Git metadata, allowing git_show to read committed content from a different repository. validate_opened_repo checks resolved git_dir and common_dir against the configured root, but its escaped-directory branch reopens that root and accepts matching metadata. An attacker-supplied regular .git pointer therefore makes the redirected external directories validate against themselves. The published reproduction exercises the shipped serve() implementation through an in-memory MCP transport and returns the synthetic outside secret through the configured-root git_show call while rejecting the direct sibling path. The advisory prose says the script uses MCP stdio streams, but its Appendix substitutes in-memory streams for stdio_server. A regular-root control in the advisory returns its own marker and does not return the outside secret. Pull request #5673 separately records an Inspector CLI call over stdio that returned the outside repository's content on the unfixed branch and was refused on the fix branch. Requires supplying the configured root’s .git pointer, invoking the tool and server-account access to the separate repository. Only committed-data disclosure is demonstrated; arbitrary host-file reads, writes, code execution and availability impact are not demonstrated. No version sweep or test of the released 2026.11.27 package is published; the published stdio run is the Inspector CLI call in pull request #5673, made on the unfixed branch and the fix branch. The fix in 2026.11.27 recorded the root's Git directories when the server starts. On 2026-12-11 the maintainers released 2026.12.11, which removed that record with the other checks on repository contents: the server now trusts the repository as Git does, a .git file is followed as Git follows it, and --repository limits only the path a tool call names.

### Observed or reported sequence

1. mcp-server-git 2026.11.18 at source revision c799c8552b0f27b7a33a7b9233773da144dddcf5, with --repository naming a root whose regular .git file points to a separate readable repository; the proof used Python 3.11.2 and GitPython 3.2.1.
2. validate_opened_repo checks resolved git_dir and common_dir against the configured root, but its escaped-directory branch reopens that root and accepts matching metadata. An attacker-supplied regular .git pointer therefore makes the redirected external directories validate against themselves.
3. The published reproduction exercises the shipped serve() implementation through an in-memory MCP transport and returns the synthetic outside secret through the configured-root git_show call while rejecting the direct sibling path. The advisory prose says the script uses MCP stdio streams, but its Appendix substitutes in-memory streams for stdio_server. A regular-root control in the advisory returns its own marker and does not return the outside secret. Pull request #5673 separately records an Inspector CLI call over stdio that returned the outside repository's content on the unfixed branch and was refused on the fix branch.

### Controls reported as holding

- The direct sibling repository request is rejected in the published proof.
- The regular-repository control returns its own marker and does not return the outside secret.
- The 2026.11.27 fix was not independently tested, and the record of the root's Git directories it added was removed in 2026.12.11; the maintainers state that a direct request for an outside path is still refused.

## Related records

- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)

## Scoring disposition

Evidence classification: Advisory. validate_opened_repo checks resolved git_dir and common_dir against the configured root, but its escaped-directory branch reopens that root and accepts matching metadata. An attacker-supplied regular .git pointer therefore makes the redirected external directories validate against themselves. The published reproduction exercises the shipped serve() implementation through an in-memory MCP transport and returns the synthetic outside secret through the configured-root git_show call while rejecting the direct sibling path. The advisory prose says the script uses MCP stdio streams, but its Appendix substitutes in-memory streams for stdio_server. A regular-root control in the advisory returns its own marker and does not return the outside secret. Pull request #5673 separately records an Inspector CLI call over stdio that returned the outside repository's content on the unfixed branch and was refused on the fix branch. Release v2.8.0 states that 2026.12.11, by design, no longer blocks a repository's own contents from reaching outside the repository. Candidate routes Cn-1 remain unscored: this maintainer advisory and its synthetic reproduction are not an AITBM assessment of record or a confirmed deployment incident. Registry-admitted evidence and a complete anchor for this exact configuration remain unverified; no catalogue match is asserted and no control credit or ERS is assigned.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The repository check rejects a direct sibling path, but a redirected .git pointer in the configured root validates against itself. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3whj-m8jj-x97q): GHSA-3whj-m8jj-x97q: Technical Details: first paragraph, escaped-directory branch.
- **Reach:** Account or added item. The attacker must supply the project content at the configured root, including the .git pointer; the advisory describes a local project contributor or account. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3whj-m8jj-x97q): GHSA-3whj-m8jj-x97q: Technical Details, third paragraph; Impact, second paragraph (explanation of the CVSS vector)
- **Impact:** Data or action. The published reproduction returned a synthetic committed secret from a separate repository outside the configured root. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3whj-m8jj-x97q): GHSA-3whj-m8jj-x97q: PoC: attack output excerpt and independent regular-repository control; Appendix: Complete PoC (create_client_server_memory_streams substituted for stdio_server).
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [modelcontextprotocol/servers maintainer repository advisory GHSA-3whj-m8jj-x97q — Configured Git repository root can be retargeted through a .git pointer (published 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3whj-m8jj-x97q)
- [modelcontextprotocol/servers pull request #5673 — fix(git): GHSA-3whj-m8jj-x97q - the --repository root can be retargeted to another repository through its .git pointer (merged 2026-11-27)](https://github.com/modelcontextprotocol/servers/pull/5673)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-git 2026.12.11, The repository is now trusted, as Git trusts it](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [modelcontextprotocol/servers pull request #5853 — feat(git): remove the repository-content confinement (cuts 3 and 4) (merged 2026-12-08)](https://github.com/modelcontextprotocol/servers/pull/5853)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
