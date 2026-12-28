# mcp-server-git before 2026.12.5: a fake Git directory in a clone could set the --repository root to any path

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git (PyPI) before 2026.12.5 started with --repository, where a clone contains a fake Git directory. Per the fix pull request #5796, the --repository path given at start-up is at or inside that directory. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory without technical detail; it lists no CVE, CVSS vector, exploitation or victim. The mechanism is taken from the maintainers' fix pull request and README, not from the advisory; the reporter's reproduction and the content exposed are not public and are not inferred here. GHSA-f3r7-67gq-3pp6 (a local account replacing the running server's root with a symbolic link), published the same day with a different principal and weakness class, is a separate record. A redirected .git pointer at the root, nested repositories, links inside the Git directory and the other mcp-server-git advisories fixed in the same release are not assessed here. The fixed release was not independently tested.

## Observation

mcp-server-git can be started with --repository, which its README at tag v2.6.0 (2026.11.27) calls the only confinement the server offers. On 2026-12-05 the modelcontextprotocol/servers maintainers published GHSA-jc92-w368-24f3, rated high and classified CWE-668. Its title says a fake Git directory in a clone can set the --repository root to any path. Versions before 2026.12.5 are listed as affected and 2026.12.5 as patched. The advisory shows a short report header with a commit identifier and states that the technical details, a reproducer and any proposed fix were given to the maintainers in a comment. The advisory gives no further detail. The fix merged the same day, pull request #5796, adds a start-up refusal and documents the cause: a --repository path at or inside a Git directory, including a directory laid out as one that a repository can track, made Git take that directory's core.worktree as the root, which can be any directory, the filesystem root included. From 2026.12.5 the server refuses to start on such a path.

### Observed or reported sequence

1. A clone contains a fake Git directory, as the advisory's title states.
2. Per the fix pull request #5796, when the server is started with a --repository path at or inside that directory, Git treats the directory as the repository and its core.worktree setting as the root, so the root that confines tool calls can be any directory. No reproduction run is published.

### Controls reported as holding

- None observed. The advisory publishes no test output. It lists mcp-server-git 2026.12.5 as patched; that release was not independently tested for this record. Unlike the repository-content checks removed in 2026.12.11, the maintainers list the start-up refusal added by this fix among what 2026.12.11 keeps (pull request #5853, Kept list).

## Related records

- Related record: [mcp-server-git-repository-root-symlink-swap-serves-another-directory-ghsa-f3r7-67gq-3pp6](../mcp-server-git-repository-root-symlink-swap-serves-another-directory-ghsa-f3r7-67gq-3pp6/README.md)
- Related record: [mcp-server-git-git-directory-symlink-and-hard-link-writes-outside-repository-ghsa-m7x8-g56j-mf4q](../mcp-server-git-git-directory-symlink-and-hard-link-writes-outside-repository-ghsa-m7x8-g56j-mf4q/README.md)
- Related record: [mcp-server-git-configured-root-git-pointer-self-validation-bypass-ghsa-3whj-m8jj-x97q](../mcp-server-git-configured-root-git-pointer-self-validation-bypass-ghsa-3whj-m8jj-x97q/README.md)
- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)
- Related record: [mcp-server-git-concurrent-alternates-rewrite-object-store-confinement-bypass-ghsa-5pwg-5xfw-x322](../mcp-server-git-concurrent-alternates-rewrite-object-store-confinement-bypass-ghsa-5pwg-5xfw-x322/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. A modelcontextprotocol/servers repository advisory published on 2026-12-05, GHSA-jc92-w368-24f3, rated high, classified CWE-668 and patched in mcp-server-git 2026.12.5, states in its title that a fake Git directory in a clone can set the --repository root to any path. It lists versions before 2026.12.5 as affected. The advisory publishes only its title, severity, weakness and version fields and says the technical details, a reproducer and any proposed fix were given to the maintainers. The maintainers' fix, pull request #5796, states the mechanism: when the --repository path is at or inside a Git directory, including a directory laid out as one that a repository can track, Git takes that directory's core.worktree as the root, which can be any directory. No reproduction output, deployment, exploitation or victim is public. The case is in scope because, by the advisory's title, content in a cloned repository can change the root that confines the server's MCP tool calls to a path the operator did not declare. The boundary is routed to Cn-1 as a candidate only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence, and under the library's scoring rule an advisory without a published reproduction carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The server confines tools to the --repository root, but took that root from the directory's own core.worktree setting without checking it contained the path given. [Source](https://github.com/modelcontextprotocol/servers/pull/5796): src/git/README.md Configuration paragraph on --repository, and server.py serve() comment on the root
- **Reach:** Anyone. The fake Git directory comes inside a cloned repository, so outside repository content is the route; no account on the victim's machine is mentioned. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-jc92-w368-24f3): Advisory title and report header
- **Impact:** Data or action. The fake directory can set the root that confines the read and write tools to any path, so the server's only confinement is lost. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-jc92-w368-24f3): Advisory title
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-jc92-w368-24f3 — git: fake Git dir in a clone can set the --repository root to any path (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-jc92-w368-24f3)
- [mcp-server-git README at tag v2.6.0 (package version 2026.11.27)](https://github.com/modelcontextprotocol/servers/blob/v2.6.0/src/git/README.md)
- [modelcontextprotocol/servers pull request #5796 — fix(git): GHSA-jc92-w368-24f3 (merged 2026-12-05)](https://github.com/modelcontextprotocol/servers/pull/5796)
- [mcp-server-git README at tag v2.7.0 (package version 2026.12.5)](https://github.com/modelcontextprotocol/servers/blob/v2.7.0/src/git/README.md)
- [modelcontextprotocol/servers pull request #5853 — feat(git): remove the repository-content confinement (cuts 3 and 4) (merged 2026-12-08)](https://github.com/modelcontextprotocol/servers/pull/5853)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
