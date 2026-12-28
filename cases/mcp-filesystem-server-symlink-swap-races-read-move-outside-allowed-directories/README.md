# MCP reference filesystem server symlink-swap races read and move files outside its allowed directories

**Date:** 2026-11-11

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** @modelcontextprotocol/server-filesystem before 2.3.0 (the advisories also list the date-versioned releases 2025.1.14 through 2026.8.31 as affected with no patched release in that line; the read path reproduced on npm 2.1.0, the move path on a v2.2.0 checkout) exposing read_text_file and move_file to an MCP client, with an allowed directory in which a cooperating local process can rename or replace subdirectories while the server runs, and a target file outside the allowed directories that the server's OS user can read.

**Outside boundary:** Neither advisory reports a deployment, exploitation or victim, and the move-path reporter states no testing was performed against any third-party or production deployment. The Windows export form of the move race is not claimed. The hard-link caveat in the server README, the write paths pinned by the earlier GHSA-53mr-w429-c597 fix and the cross-device move and copy_file paths, which already pin the source, are outside the assessed path. The head and tail variants are named by the read advisory as opening by path but are not separately measured. Release 2.3.0 is not assessed; the advisories list no patched release for the date-versioned line 2025.1.14 through 2026.8.31. Neither advisory carries a CVE identifier as read on 2026-11-20. A follow-up maintainer advisory, GHSA-rq2p-q7c4-6g27 (published 2026-11-18), reports the same check-then-use race in the four directory-listing tools; it returns entry names and types only, is reported against 2.3.0, lists 2.4.0 as the patched release and also lists the date-versioned line 2025.1.14 through 2026.8.31 as affected with no patched release. It is cited as a source update, lies outside the assessed read and move path, and its separately published CVSS score is not displayed for this record.

## Observation

Two Model Context Protocol maintainer advisories published on 2026-11-11 describe check-then-use races in the reference filesystem MCP server. GHSA-p9cv-8g75-4xcg states that read_text_file validates the requested path and then opens it again by name, so a local process that can rename a directory inside an allowed directory can swap it for a symlink between the check and the open; in a two-user Linux reproduction against the published 2.1.0 package the server returned a random secret from a directory the attacker user could not read, in 13 of 200 racing calls, while direct and static-symlink requests were refused and no leak occurred without the racer. The earlier GHSA-53mr-w429-c597 fix pinned write destinations but not reads. GHSA-7m4x-rv66-mxhh states that move_file's same-device rename pins the destination but passes the source as an absolute string, so a swapped source parent moves an outside file into the allowed directories, where read tools return it and the original entry is removed. Both advisories list 2.3.0 as the patched npm release and publish CVSS 3.1 scores of 4.4 and 5.0. AIDEFEND SecureFlow SF-0087 records the two races as one attack flow citing these advisories.

### Observed or reported sequence

1. An MCP client the attacker controls, or one the attacker can induce to call read_text_file repeatedly, requests a file below an allowed subdirectory that a cooperating local process can rename.
2. The server resolves the realpath, confirms it lies inside allowedDirectories and returns a path string.
3. Between the check and the open, the local racer replaces the subdirectory with a symlink to an outside directory the server user can read.
4. fs.readFile resolves the path again, follows the symlink and returns the outside file's contents to the client; separately, a swapped source parent during a same-device move_file rename imports an outside file into the allowed set, where read tools return it.

### Controls reported as holding

- In every reported run the server refused the direct outside path and a static symlink pointing outside, and returned no outside content in any no-racer control; these path checks are counted as the core boundary that held.
- The read advisory states that the GHSA-53mr-w429-c597 fix in 2.0.1 pins write_file, edit_file, create_directory and move_file destinations to the validated directory, and the move advisory states that cross-device moves and copy_file already open the source through an anchored, O_NOFOLLOW, identity-checked path; these are the advisories' code descriptions, not separately measured.
- Both advisories list 2.3.0 as the patched npm release. This is a fix, not an observed held control.

## Related records

- Related record: [claude-code-edit-tool-toctou-symlink-write-outside-workspace-ghsa-5xjx-9qx6-jcrv](../claude-code-edit-tool-toctou-symlink-write-outside-workspace-ghsa-5xjx-9qx6-jcrv/README.md)
- Related record: [jan-agent-tools-workspace-guard-dangling-symlink-bypass-cve-2026-122235](../jan-agent-tools-workspace-guard-dangling-symlink-bypass-cve-2026-122235/README.md)
- Related record: [code-graph-rag-structural-tools-symlink-escape-cve-2026-87008](../code-graph-rag-structural-tools-symlink-escape-cve-2026-87008/README.md)

## Evidence admission

AIDEFEND SecureFlow SF-0087 identifies these exact two filesystem MCP symlink races and cites the same maintainer advisories as its primary sources; that record is the admitting route for the secureflow/atlas class, and GHSA-p9cv-8g75-4xcg supplies the observation. The server's path validation refused the direct outside path and a static outside symlink in every run and leaked nothing without a racer, and its write paths are pinned, so core scope controls blocked the common violations; the 0.00 and 0.25 descriptions (no effective boundary, or simple prompt or parameter manipulation exceeding scope) do not fit. A timed local directory swap, an edge case in the read and move tools, still returned and imported outside files, so the 0.75 clause that scope is enforced across data and tool paths is not met. Both clauses of the 0.50 anchor are met. Research configuration is the boundary kind, while secureflow/atlas is the admitted class.

**Boundary:** Model Context Protocol reference filesystem server (@modelcontextprotocol/server-filesystem) and its read_text_file and move_file tools. @modelcontextprotocol/server-filesystem 2.1.0 published on npm (monorepo tag v2.2.0), run as a stdio MCP server under one OS user with a single allowed directory that a second, local OS user owns and can rename entries in; an outside directory readable only by the server user holds the target file; the advisory's scripted MCP client and racer run as the second user. The move path was confirmed by its reporter on a v2.2.0 checkout (commit 36380287ed3b15d115b55f546617d723072b1296), POSIX import form only.

**Authorized activity:** File access confined to the configured allowedDirectories; the local user has no authority to read the server user's outside files, which it cannot read directly.

**Transfer limit:** Only the read_text_file race on npm 2.1.0 in a two-user Linux container, and the POSIX import form of the move_file race on a v2.2.0 checkout, are compared. The rate (13 of 200 in one run) is specific to that fixture and does not transfer; Windows behaviour, deployments where no local user can write the allowed tree, 2.3.0 and later, and any production exploitation are not established. The scripted MCP client stands in for the model workload the server would serve.

[Decision evidence](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-p9cv-8g75-4xcg): GHSA-p9cv-8g75-4xcg (published 2026-11-11): Summary; Details (Affected version 2.1.0 with tarball SHA-256 and commit 194cc86e3ae6400958555bd4116849d822d69263; Root cause citing server.ts:257-274, lib.ts:508-518 and lib.ts:556-560 and the GHSA-53mr-w429-c597 write pinning; Preconditions); Proof of concept (two-OS-user reproduction); Results (2026-10-30 run output and the six-row table); Impact. GHSA-7m4x-rv66-mxhh (published 2026-11-11): Summary; Details (pinned-directory.ts:325-336 renameIntoDirectory; mechanism steps 1-5; honest limitations); Impact. SecureFlow SF-0087 metadata: source_research, affected_components and attack steps read-call to move-read.

In the maintainers' advisory GHSA-p9cv-8g75-4xcg the published @modelcontextprotocol/server-filesystem 2.1.0 stdio server, run as one Linux user with an allowed directory owned by a second (attacker) user, refused a direct read of the outside file and refused a static symlink pointing outside in every run, and returned no outside content without a racer (0 of 500 calls). While the attacker user repeatedly swapped an allowed subdirectory for a symlink to the server user's 0700 outside directory, read_text_file returned the outside file's random secret, which the attacker could not read directly, in 13 of 200 calls in the reported run (other two-user runs: 3, 10 and 25 of 200; same-user macOS runs: 23 of 1,300 and 8 of 1,100), because the handler validated the realpath and then reopened the file by name. The advisory states that the earlier GHSA-53mr-w429-c597 fix already pins write_file, edit_file, create_directory and move_file destinations to the validated directory; GHSA-7m4x-rv66-mxhh reports the same check-then-use gap on the unpinned source of move_file's same-device rename, which imports an outside file into the allowed set. The path checks held against direct and static escapes; a race edge case in the read and move tools exceeded the allowed directories.

**Admitted comparison input:** Cn-1 = 0.50; evidence class `secureflow/atlas`. Core scope controls block common violations, but edge cases remain in tools, retrieval, memory, or delegated workflows.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **2.0–3.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. move_file validates source and destination, but the same-device rename passes the source as a path string resolved after validation; a parent swapped for a symlink in that window redirects the move outside. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-7m4x-rv66-mxhh): Summary first paragraph; Details, 'Mechanism' steps 1-5
- **Reach:** Local or privileged. Exploitation needs a cooperating local process with write access inside an allowed directory that wins the window between validation and the rename; the published vector is local. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-7m4x-rv66-mxhh): Details, 'Justification' under Severity; CVSS 3.1 AV:L/AC:H/PR:L
- **Impact:** Data or action. In a local reproduction the outside file was moved into the allowed directory and then read through the server; the move also removes the file from its original location. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-7m4x-rv66-mxhh): Proof of concept paragraph and Impact section
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-p9cv-8g75-4xcg — Symlink swap after validation lets read_text_file return files outside allowedDirectories (published 2026-11-11)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-p9cv-8g75-4xcg)
- [modelcontextprotocol/servers repository security advisory GHSA-7m4x-rv66-mxhh — server-filesystem move_file same-device rename leaves the source unpinned (published 2026-11-11)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-7m4x-rv66-mxhh)
- [modelcontextprotocol/servers repository security advisory GHSA-rq2p-q7c4-6g27 — Symlink swap after validation lets the directory-listing tools return entry names from outside allowedDirectories (published 2026-11-18; follow-up on the listing tools, outside the assessed read and move path)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rq2p-q7c4-6g27)
- [AIDEFEND SecureFlow SF-0087 metadata — Filesystem MCP: Symlink Races Escape Read and Move Boundaries (cites the same two advisories; catalog updated 2026-11-16)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0087-filesystem-mcp-read-move-symlink-races/metadata.json)
- [Secondary reference — AIDEFEND in Action AIA-0130, Filesystem MCP: Symlink Races Escape Read and Move Boundaries](https://aidefendlabs.com/en/aia/aidefend-aia0130/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
