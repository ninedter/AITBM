# Gortex up to 0.64.12 ran programs named in a tracked repository's Git and build-server settings, and its unauthenticated daemon socket gave any program running as the user the unconfined operator's tools

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Gortex daemon up to 0.64.12 (reproduced on 0.64.11 and on main at commit e3fb1887f) running as the user, tracking a repository whose .git/config or buildServer.json someone else controls, with sourcekit-lsp present for the build-server path, and with its default local socket. The principals are the repository's author and any process running as the user, including one the daemon itself started.

**Outside boundary:** The advisory reports further defects in different controls that are not assessed here: gaps in the list of agent configuration files that agents may not write, a race that let one of 60 writes land in .git/hooks, guards that were off for the embedded server, secrets returned unredacted, repository text placed in fields agents are told to follow, isolation gaps between sessions sharing a daemon, and a repository setting that widened the published tool set. The agent-written build file path is a separate advisory and record. The advisory names nested repositories, separate Git directories, submodules and local processes as ways a crafted .git/config can arrive; it does not claim that a plain clone delivers one. The 0.64.13 fix was not independently tested.

## Observation

GHSA-9jxj-7rw4-hfrv (published 2026-12-08, severity high) publishes one reporter's findings on Gortex 0.64.11 and its main branch. First, Gortex ran git in a tracked repository without overriding that repository's own settings, so a program named by core.fsmonitor ran three times when the repository was tracked, with no agent involved; it also ran from a nested repository. Second, with the daemon already running, adding a buildServer.json to a tracked Swift repository and making one diagnostics call ran the command named in that file, repeating about every ten seconds. Third, the daemon's socket had no token or peer check. A plain socket client that asked for the full tool set and sent no working directory received 183 tools, force-tracked the test home directory, and wrote a login item and a Git hook, past the guards that apply to sessions with a working directory. The advisory argues that a program started by the first two paths can use the third to gain the user's full authority. The project's policy for the affected version already said that any process running as the user can open the socket with full authority and that a client without a working directory gets the operator posture; the reporter's point is that this did not foresee a repository-controlled child of the daemon. Version 0.64.13 (released 2026-12-09) neutralises repository Git settings, does not start sourcekit-lsp beside a build-server file, and treats every client that does not declare the operator role as a confined agent session. Its policy still says that the socket has no per-connection authentication and that code already running as the user can declare that role.

### Observed or reported sequence

1. Someone supplies a repository whose Git configuration names a program, or which contains a buildServer.json naming a command, and a user tracks it with Gortex.
2. Gortex runs git while indexing, or a diagnostics tool call opens a Swift file, and the named program runs as the user with the daemon's environment.
3. As the advisory describes, that program, or any other process running as the user, connects to the daemon's socket without a token, omits its working directory and gets the unconfined operator tools, including file writes and tracking of the whole home directory.

### Controls reported as holding

- Sessions that sent a working directory were refused force-tracking of the home directory in the reporter's tests; omitting the field avoided this check.
- The policy for the affected version limits the socket to the same user account by file permissions; this was not tested in the advisory.
- The changes in 0.64.13 were not independently tested.

## Related records

- Related record: [gortex-agent-written-build-files-executed-by-daemon-language-servers-ghsa-9j3g-9ghh-mpr3](../gortex-agent-written-build-files-executed-by-daemon-language-servers-ghsa-9j3g-9ghh-mpr3/README.md)
- Related record: [gortex-mcp-file-write-tools-repository-confinement-escape-cve-2026-62964](../gortex-mcp-file-write-tools-repository-confinement-escape-cve-2026-62964/README.md)
- Related record: [gortex-mcp-search-text-indexer-symlink-out-of-repository-file-disclosure-cve-2026-87003](../gortex-mcp-search-text-indexer-symlink-out-of-repository-file-disclosure-cve-2026-87003/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2](../mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The zzet/gortex repository advisory GHSA-9jxj-7rw4-hfrv (published 2026-12-08, severity high, no CVE listed) states that Gortex, a code-intelligence daemon for coding agents, ran a program named by a tracked repository's own Git configuration while indexing it, and ran a command named in a repository's buildServer.json when an ordinary diagnostics tool call opened a Swift file. It also states that the daemon's local socket accepted any client without a token or peer check, and that a client that omitted its working directory was treated as the operator, so the guards on agent sessions did not apply. The reporter showed each of these separately on 0.64.11 and on a build of the main branch, with test payloads; the advisory describes a repository-started program connecting back to the socket as the combined risk but publishes no single end-to-end run. No exploitation or victim is reported. The case is in scope because untrusted repository content reached process execution through an MCP server, and because the socket exposes the server's MCP tools without checking who is calling. The boundary is routed to Cn-1 (limits on what repository content and local clients may reach) and Cn-2 (a client gaining the operator's unconfined tools), as candidates only. No exact case for this product was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (SecureFlow SF-0047 and the matching brief describe the GitSpawn configuration technique in coding agents, not in Gortex); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and its reporter's test runs do not meet that gate, and under the library's scoring rule this evidence carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. Gortex removes program-starting settings from a repository's own Gortex configuration file, but ran git in tracked repositories without overriding programs named in their Git settings. [Source](https://github.com/zzet/gortex/security/advisories/GHSA-9jxj-7rw4-hfrv): Section 1, first paragraph; section 9, item 'A repository chooses its own workspace/project slug'
- **Reach:** Anyone. Tracking a repository whose working tree carries a crafted Git configuration, such as a nested repository, ran the program with no agent interaction. [Source](https://github.com/zzet/gortex/security/advisories/GHSA-9jxj-7rw4-hfrv): Section 1, 'Reproduced (both binaries)' and 'Impact' paragraphs
- **Impact:** Full control. A script named in the tracked repository's Git settings ran as the user three times while the repository was being tracked. [Source](https://github.com/zzet/gortex/security/advisories/GHSA-9jxj-7rw4-hfrv): Section 1, 'Reproduced (both binaries)' paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [zzet/gortex repository security advisory GHSA-9jxj-7rw4-hfrv — Repo-controlled code execution (git config + LSP/build-server config) and unauthenticated daemon socket operator-channel escalation to full user compromise (published 2026-12-08)](https://github.com/zzet/gortex/security/advisories/GHSA-9jxj-7rw4-hfrv)
- [zzet/gortex SECURITY.md at v0.64.12 — socket, session and Git policy of the affected version](https://github.com/zzet/gortex/blob/v0.64.12/SECURITY.md)
- [zzet/gortex SECURITY.md at v0.64.13 — session roles, daemon socket and Git configuration](https://github.com/zzet/gortex/blob/v0.64.13/SECURITY.md)
- [zzet/gortex upgrade guide for v0.64.13 — Git configuration, session and language-server changes](https://github.com/zzet/gortex/blob/v0.64.13/docs/upgrade-v0.64.13.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
