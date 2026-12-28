# mcp-server-git started with --repository returned files from outside the allowed repository when the repository's own index or settings named them (GHSA-r2q8-f657-4r56 and three advisories of 2026-12-05)

**Date:** 2026-11-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: PyPI mcp-server-git started with --repository, before 2026.11.18 for crafted index entries, before 2026.12.5 for index entries under a symbolic link and for core.attributesFile, and from 2026.10.28 to before 2026.12.5 for refusal messages, opening an allowed or nested repository whose .git directory came from another party. No deployment, model or MCP client is identified.

**Outside boundary:** These are maintainer advisories, one with a reporter's local test using fake data; no exploitation or victim is stated, and no real MCP client was used. The reporter notes that an attacker with this control of a .git directory could at the time already run a command through a separate configuration defect; program execution is a separate record. Redirected Git directories, the configured root's own pointer and rewritten alternates files are also separate records. The advisories that let tools write outside the repository are not covered. From 2026.12.11 the maintainers document following a repository's contents as intended behavior; that decision is not assessed as a defect. No version was independently tested.

## Observation

GHSA-r2q8-f657-4r56 (published 2026-11-18, medium, CWE-22, affected before 2026.11.18) reports that with --repository set the server checked the directories Git opens, alternate object stores and links, but not the paths listed in .git/index. Git reads an index entry such as ../outside/secret relative to the working tree, so git_diff_unstaged and git_diff returned the content of any file the server's user could read, and git_status showed whether an outside path existed. The reporter's run on the published 2026.11.11 package over stdio returned both witness files, also through a repository vendored inside the allowed one, while a control with an alternates file was refused, showing that confinement was active. The report states that the content lands in the model's context through tools annotated read-only. Three advisories published on 2026-12-05 and fixed in 2026.12.5 name further paths by title only: index entries under a symbolic link (GHSA-22r3-h6hh-63g4, high, CWE-59), core.attributesFile (GHSA-q89q-hqvh-9586, medium, CWE-73) and refusal messages that reveal where outside links point (GHSA-6g9w-qjjm-36hh, low, CWE-209). None lists a CVE. On 2026-12-11 the maintainers released 2026.12.11, which removed the checks on repository contents, index entries included; --repository now limits only the path a tool call names.

### Observed or reported sequence

1. Someone supplies a repository with a prepared .git directory, for example an unpacked archive, a shared folder or a repository vendored inside the user's own project.
2. The server, started with --repository, accepts it because the directories it checks are inside the allowed repository; the index entries or path settings that point outside are not checked.
3. The client calls git_diff_unstaged, git_diff or git_status, which are annotated read-only, and the server returns outside file content or path information to the model.

### Controls reported as holding

- In the reporter's run a nested repository with an alternates file was refused, so the existing confinement check worked for that case; it did not cover index entries.
- The reporter states that Git refuses to commit or check out such entries, so no write or command execution followed from the crafted index.
- The 2026.11.18 and 2026.12.5 fixes were not independently tested, and the checks they added were removed in 2026.12.11.

## Related records

- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)
- Related record: [mcp-server-git-configured-root-git-pointer-self-validation-bypass-ghsa-3whj-m8jj-x97q](../mcp-server-git-configured-root-git-pointer-self-validation-bypass-ghsa-3whj-m8jj-x97q/README.md)
- Related record: [mcp-server-git-concurrent-alternates-rewrite-object-store-confinement-bypass-ghsa-5pwg-5xfw-x322](../mcp-server-git-concurrent-alternates-rewrite-object-store-confinement-bypass-ghsa-5pwg-5xfw-x322/README.md)
- Related record: [mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2](../mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2/README.md)
- Related record: [mcp-server-git-unvalidated-tool-paths-and-refs-git-init-diff-add-prompt-injection-code-execution-chain-cve-2025-68143](../mcp-server-git-unvalidated-tool-paths-and-refs-git-init-diff-add-prompt-injection-code-execution-chain-cve-2025-68143/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. Four modelcontextprotocol/servers repository advisories state that, with --repository set, paths named inside a repository's own metadata led mcp-server-git tools to disclose files or locations outside the allowed repository. GHSA-r2q8-f657-4r56 (2026-11-18, medium) publishes a reproduction: a hand-written .git/index with ../ entries made git_diff_unstaged and git_diff return the full content of two outside files on 2026.11.11. Three advisories of 2026-12-05 give only titles and metadata: index entries under a symbolic link leak outside files (GHSA-22r3-h6hh-63g4, high), core.attributesFile leaks parts of outside files (GHSA-q89q-hqvh-9586, medium), and refusal messages leak where outside links point (GHSA-6g9w-qjjm-36hh, low). What is common is the --repository confinement, the supplier of the .git directory as principal and disclosure as the effect; what differs is the metadata that names the outside path. Release v2.8.0 states that 2026.12.11 no longer blocks a repository's own contents from reaching outside the repository. The case is in scope because tool calls returned files outside the server's declared scope. The boundary is routed to Cn-1, as a candidate only. No exact case for these defects was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate route admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories and a reporter's test run do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. With --repository set, the server checked Git directories, alternates and links, but nothing checked the paths listed in the repository's index file. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-r2q8-f657-4r56): Summary, first paragraph; 'Root cause'
- **Reach:** Anyone. The attack starts from a repository whose .git directory the attacker prepared, such as an unpacked archive, shared folder or nested repository that the server opens. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-r2q8-f657-4r56): Impact, paragraph beginning 'Condition'
- **Impact:** Data or action. In the test, read-only diff tools returned the full content of two fake files outside the allowed repository. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-r2q8-f657-4r56): Steps to reproduce, table rows T1 and T2, and script output
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-r2q8-f657-4r56 — mcp-server-git 2026.11.11: a crafted .git/index makes read-only tools return files outside the --repository boundary (published 2026-11-18)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-r2q8-f657-4r56)
- [modelcontextprotocol/servers repository security advisory GHSA-22r3-h6hh-63g4 — git: index entries under a symlink leak files outside --repository (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-22r3-h6hh-63g4)
- [modelcontextprotocol/servers repository security advisory GHSA-q89q-hqvh-9586 — git: core.attributesFile lets a repo leak parts of files outside --repository (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-q89q-hqvh-9586)
- [modelcontextprotocol/servers repository security advisory GHSA-6g9w-qjjm-36hh — mcp-server-git: --repository refusals leak where outside symlinks point (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6g9w-qjjm-36hh)
- [mcp-server-git README at tag v2.7.0 (release containing 2026.12.5), Configuration section](https://github.com/modelcontextprotocol/servers/blob/v2.7.0/src/git/README.md)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-git 2026.12.11, The repository is now trusted, as Git trusts it](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [modelcontextprotocol/servers pull request #5853 — feat(git): remove the repository-content confinement (cuts 3 and 4) (merged 2026-12-08)](https://github.com/modelcontextprotocol/servers/pull/5853)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
