# mcp-server-git before 2026.12.5 ran programs named in an opened repository's own Git configuration when its tools were called, including the read-only git_status: 14 maintainer advisories from 2026-11-11 to 2026-12-05

**Date:** 2026-11-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: PyPI mcp-server-git before 2026.12.5, with or without --repository, opening a repository whose .git directory or checked-out submodule was prepared by someone else, for example an unpacked archive, a shared folder or a vendored tree. An MCP client calls a Git tool, and the program runs with the server process's privileges and environment. Individual advisories give narrower ranges and Git versions. No deployment, model or MCP client is identified.

**Outside boundary:** These are maintainer advisories with reporters' test runs, not an incident; no exploitation or victim is stated. A plain git clone or a GitHub source archive does not carry the configuration. Five advisories publish no mechanism beyond their title. The Git LFS case (GHSA-6663-fm5v-gqm5) and disclosure of files outside --repository are separate records. From 2026.12.11 the maintainers document running a repository's configured programs as intended behavior for trusted repositories; that design decision is recorded here but not assessed as a defect. No version was independently tested.

## Observation

GHSA-6hqx-gqrx-c5r2 (2026-11-11, high) reports that mcp-server-git overrode only core.quotepath, so a call to the read-only git_status on the published 2026.11.4 package ran the program named by core.fsmonitor in a nested repository's .git/config, with the server's environment, and read a file outside the repository; diff.external did the same through the unstaged and staged diff tools. Version 2026.11.11 overrode a list of program-naming settings. Five advisories of 2026-11-18 (all high, fixed in 2026.11.18) describe gaps: automatic maintenance after git_merge running gc.recentObjectsHook, a promisor remote whose transport program ran when read-only tools needed a missing object, an include file created by the merged branch, a filter driver with an empty name, and a submodule's own configuration. Eight advisories of 2026-12-05 (three high, five critical, fixed in 2026.12.5) add a nested submodule's transport helper, hooks defined in configuration with Git 2.54 or later, an include file read by a command's own child processes, gpg.program, submodules hidden by gitlink mode or an unexpandable sparse index, core.worktree, and a hidden .git inside a bare repository. On 2026-12-11 the maintainers released 2026.12.11, which removed the server's hardening against hostile repositories: it now follows Git's own model, in which the repository is trusted and its configured filters, drivers and hooks run. Their pull request records a repository-defined filter running during git_diff_unstaged after the change, including in a session driven by Claude Code.

### Observed or reported sequence

1. Someone supplies a repository with its .git directory intact, for example in an archive, a shared folder or a vendored tree, whose configuration or submodule names a program.
2. A user opens it with an AI client that has mcp-server-git, and the client calls a tool. In the published runs git_status, the diff tools, git_show or git_branch were enough for some paths; others needed git_add, git_checkout, git_merge or git_commit.
3. Git reads the setting the server did not override and runs the named program with the server process's privileges and environment, while the tool returns an ordinary result.

### Controls reported as holding

- Reporters' control runs without the configured program ran nothing, and in GHSA-vv37-2wgg-9rq6 a filter written directly in .git/config and a late core.fsmonitor setting did not run through the server on 2026.11.27 although they ran under plain Git.
- Delivery needs the .git directory to arrive intact; the advisories state that a plain git clone does not carry the configuration.
- The --repository setting did not prevent execution in the runs that tested it. The 2026.11.11, 2026.11.18 and 2026.12.5 fixes were not independently tested, and the hardening they added was removed in 2026.12.11.

## Related records

- Related record: [mcp-server-git-repository-lfs-config-program-execution-ghsa-6663-fm5v-gqm5](../mcp-server-git-repository-lfs-config-program-execution-ghsa-6663-fm5v-gqm5/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [mcp-server-git-repository-metadata-paths-disclose-files-outside-repository-flag-crafted-index-ghsa-r2q8-f657-4r56](../mcp-server-git-repository-metadata-paths-disclose-files-outside-repository-flag-crafted-index-ghsa-r2q8-f657-4r56/README.md)
- Related record: [mcp-server-git-unvalidated-tool-paths-and-refs-git-init-diff-add-prompt-injection-code-execution-chain-cve-2025-68143](../mcp-server-git-unvalidated-tool-paths-and-refs-git-init-diff-add-prompt-injection-code-execution-chain-cve-2025-68143/README.md)
- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)
- Related record: [goose-gitspawn-repository-review-cve-2026-72718](../goose-gitspawn-repository-review-cve-2026-72718/README.md)
- Related record: [hermes-agent-gitspawn-first-message-cve-2026-71963](../hermes-agent-gitspawn-first-message-cve-2026-71963/README.md)
- Related record: [openlore-openspec-version-lookup-runs-analysed-repository-javascript-mcp-prepare-spec-generation-ghsa-f8qr-hvhc-wv25](../openlore-openspec-version-lookup-runs-analysed-repository-javascript-mcp-prepare-spec-generation-ghsa-f8qr-hvhc-wv25/README.md)
- Related record: [agentica-workspace-write-sandbox-nested-git-repository-fsmonitor-runs-on-host-cve-2026-154724](../agentica-workspace-write-sandbox-nested-git-repository-fsmonitor-runs-on-host-cve-2026-154724/README.md)
- Related record: [kicad-mcp-pro-untrusted-project-folder-chooses-program-server-runs-env-file-and-windows-lookup-ghsa-735w-q533-jx2w](../kicad-mcp-pro-untrusted-project-folder-chooses-program-server-runs-env-file-and-windows-lookup-ghsa-735w-q533-jx2w/README.md)
- Related record: [local-operator-guard-and-automatic-git-checks-run-programs-named-in-repository-git-config-before-approval-ghsa-cfrm-77rq-mj57](../local-operator-guard-and-automatic-git-checks-run-programs-named-in-repository-git-config-before-approval-ghsa-cfrm-77rq-mj57/README.md)
- Related record: [github-agentic-workflows-cache-memory-maintenance-runs-agent-set-git-gc-hook-on-runner-host-ghsa-6qjx-fg8m-w7mf](../github-agentic-workflows-cache-memory-maintenance-runs-agent-set-git-gc-hook-on-runner-host-ghsa-6qjx-fg8m-w7mf/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. Fourteen modelcontextprotocol/servers repository advisories, published 2026-11-11 to 2026-12-05 (nine high, five critical, no CVE listed), state that mcp-server-git ran programs named by an opened repository's own Git configuration, or by a checked-out submodule's, when an MCP client called its tools. What is common is the control, the server's promise not to run a program a repository names, and the principal, whoever supplied the repository's .git directory; what differs is the configuration path that escaped it. The first (GHSA-6hqx-gqrx-c5r2) shows core.fsmonitor running during the read-only git_status; 2026.11.11 answered with a list of overridden settings, and the later advisories describe settings, drivers, submodules, hooks and include files that the list missed. Nine advisories publish a reproduction with a control run; five publish only a title, severity and versions. No model-driven client, deployment, exploitation or victim is reported in them. Release v2.8.0 states that 2026.12.11 then removed this hardening on purpose and trusts the repository as Git does. The case is in scope because repository content reaches process execution through MCP tool calls outside the server's stated limits. The boundary is routed to Cn-1 (tool scope) and Cn-2 (a read-only tool call amplified into command execution), as candidates only. No exact case for this server was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (SecureFlow SF-0047 and the matching brief describe the GitSpawn configuration technique in coding agents, not in mcp-server-git); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories and their reporters' test runs do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The advisory says read-only inspection must not run the repository's code, but the server never overrode program-naming settings in the repository's own configuration, even when confined to a workspace. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2): Original report: Summary; Root cause; Steps to reproduce, step 3; Observed vs expected
- **Reach:** Anyone. The attack starts when the user opens a repository that arrived with its .git directory intact, such as an archive or shared folder. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2): Original report, Attack delivery
- **Impact:** Full control. In the reported test, a git_status call ran the repository-named program with the server's environment and read a file outside the repository. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2): Original report, Steps to reproduce, step 4
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-6hqx-gqrx-c5r2 — mcp-server-git: arbitrary command execution via a repository's own Git configuration (core.fsmonitor) during read-only tools (published 2026-11-11)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2)
- [modelcontextprotocol/servers repository security advisory GHSA-h2g3-rwxm-xfm3 — mcp-server-git: git_merge runs gc.recentObjectsHook from the repository's own config (published 2026-11-18)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-h2g3-rwxm-xfm3)
- [modelcontextprotocol/servers repository security advisory GHSA-87qg-cmw8-jc5m — mcp-server-git: a repository's promisor configuration runs a program during a lazy fetch (published 2026-11-18; updated 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-87qg-cmw8-jc5m)
- [modelcontextprotocol/servers repository security advisory GHSA-9vjp-x34c-xg6v — mcp-server-git: a config include created by the merged branch runs a command during git_merge (published 2026-11-18)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-9vjp-x34c-xg6v)
- [modelcontextprotocol/servers repository security advisory GHSA-pm7p-vphh-2cg7 — mcp-server-git: a repository's own config runs a command, because the hardening misses an empty driver name (published 2026-11-18)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-pm7p-vphh-2cg7)
- [modelcontextprotocol/servers repository security advisory GHSA-8wv7-r664-7594 — mcp-server-git: a submodule's own configuration still runs programs on git_diff, git_checkout and git_add (published 2026-11-18; updated 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-8wv7-r664-7594)
- [modelcontextprotocol/servers repository security advisory GHSA-33p6-82cm-6c2c — mcp-server-git: executes a nested submodule transport helper through git_add (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-33p6-82cm-6c2c)
- [modelcontextprotocol/servers repository security advisory GHSA-j4hr-p3xr-v32q — mcp-server-git: a repository's config-based hooks (Git 2.54+) run a program on git_status despite the hook hardening (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-j4hr-p3xr-v32q)
- [modelcontextprotocol/servers repository security advisory GHSA-vv37-2wgg-9rq6 — mcp-server-git: a filter defined in an include file that a git command creates is run by that command's own child processes (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-vv37-2wgg-9rq6)
- [modelcontextprotocol/servers repository security advisory GHSA-3r4g-w7c3-fqrx — mcp-server-git: runs a repo's gpg.program via git_merge and git_branch (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3r4g-w7c3-fqrx)
- [modelcontextprotocol/servers repository security advisory GHSA-72h3-v69g-xwxj — mcp-server-git: git_add runs submodule filter commands when gitlink mode is not 160000 (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-72h3-v69g-xwxj)
- [modelcontextprotocol/servers repository security advisory GHSA-crwj-9h86-9238 — mcp-server-git: unexpandable sparse index lets submodule filter drivers run (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-crwj-9h86-9238)
- [modelcontextprotocol/servers repository security advisory GHSA-pjvq-3c9r-6h2q — mcp-server-git: harden_repo ignores core.worktree, so repository-defined filters run (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-pjvq-3c9r-6h2q)
- [modelcontextprotocol/servers repository security advisory GHSA-xg98-h8vw-5545 — mcp-server-git: --repository checks a bare repo but runs a hidden .git's filter (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-xg98-h8vw-5545)
- [modelcontextprotocol/servers release v2.7.0 (published 2026-12-05) — security advisories table for mcp-server-git 2026.12.5](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-git 2026.12.11, The repository is now trusted, as Git trusts it](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [modelcontextprotocol/servers issue #5839 — git: align the threat model with git's (trusted repositories) and remove the hardening it retires (opened 2026-12-07, closed 2026-12-11)](https://github.com/modelcontextprotocol/servers/issues/5839)
- [modelcontextprotocol/servers pull request #5849 — feat(git): remove the program-execution hardening (cut 1) (merged 2026-12-08)](https://github.com/modelcontextprotocol/servers/pull/5849)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
