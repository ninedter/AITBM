# MCP reference filesystem server: the path its allowed-directory check compared was not the path the file operation used, so another letter case, a trailing quote or space, or a non-UTF-8 directory name led outside the allowed directories

**Date:** 2026-10-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @modelcontextprotocol/server-filesystem with one or more allowed directories, serving an MCP client and model. For GHSA-4gxg-m5jx-9j57: 2026.8.31, and 1.0.0 to before 2.0.1, on a case-insensitive file system, with a symlink inside an allowed directory that points outside it. For GHSA-7rgq-gccq-qphx: 2025.8.21 to 2026.8.31, and 1.0.0 to before 2.0.1, where a sibling of an allowed directory has the same name plus a trailing quote or whitespace character. For GHSA-v9mf-5f74-gfqh: before 2.4.2, with an allowed directory whose name is not valid UTF-8. No deployment, model or MCP client is identified.

**Outside boundary:** These are maintainer repository advisories; none lists a CVE identifier, exploitation or a victim. The timed symlink-swap races in the same server, and the --read-only-dir write protection inside the allowed directories, are separate boundaries with their own records. The first advisory's side note about an allowed directory replaced by a symlink after start-up is described by its reporter as hardening, not as a separate claim, and is not assessed. The effect on macOS and Windows was not tested by the reporter of the letter-case fault. The fixed releases were not independently tested.

## Observation

The Model Context Protocol reference filesystem server lets a model read and write files, but only inside directories the user allows. Three maintainer advisories describe ways in which the name that was checked differed from the name the operating system used. In GHSA-4gxg-m5jx-9j57 (CWE-59, CWE-178), releases 2026.8.31, 1.0.0 and 2.0.0 looked up a missing path component by exact spelling. On a case-insensitive file system a request for LINK/a therefore did not match an existing symlink named link; the rest of the path was returned without being resolved, and the operating system followed the symlink when it created the file. The reporter's run on a case-folded Linux mount refused the exact spelling but created one directory and two files outside the allowed directory and moved a third file there. Existing outside files could not be read or overwritten this way. The advisory calls this a regression, because 2026.7.10 refused the same calls. In GHSA-7rgq-gccq-qphx (CWE-22, CWE-436), the check ran on a copy of the path with a trailing quote or whitespace character removed, while the file operation used the original, so a sibling directory with that suffix was accepted; the published test read a file from such a sibling. GHSA-v9mf-5f74-gfqh (CWE-176) states only that a non-UTF-8 allowed directory resolves to a sibling symlink. The first two are fixed in 2.0.1 and the third in 2.4.2. The first two advisories list no patched release for the date-versioned packages and warn that package managers will not offer 2.0.1 as an upgrade to them.

### Observed or reported sequence

1. An allowed directory contains a symlink that points outside it, for example from a cloned repository, or a sibling directory exists whose name is the allowed name plus a quote or space, as the first two advisories describe.
2. Content the model reads steers it into a file tool call whose path uses another letter case for the symlink, or the sibling's name; both advisories name prompt injection as one route.
3. The server's check compares a different string from the one the file operation uses, accepts the path, and the operation takes effect outside the allowed directories.

### Controls reported as holding

- In the reporter's run for GHSA-4gxg-m5jx-9j57 the exactly spelled symlink path was refused, and reading, overwriting or editing an existing outside file through the other spelling was also refused.
- Release 2026.7.10 refused all five test calls in the same run, according to the same advisory.
- The advisories list 2.0.1 and 2.4.2 as fixed. These are fixes, not observed held controls, and were not independently tested.

## Related records

- Related record: [mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories](../mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories/README.md)
- Related record: [mcp-filesystem-server-read-only-dir-write-protection-bypass-letter-case-symlink-unicode-twin-ghsa-74fx-4rhc-wgcp](../mcp-filesystem-server-read-only-dir-write-protection-bypass-letter-case-symlink-unicode-twin-ghsa-74fx-4rhc-wgcp/README.md)
- Related record: [jan-agent-tools-workspace-guard-dangling-symlink-bypass-cve-2026-122235](../jan-agent-tools-workspace-guard-dangling-symlink-bypass-cve-2026-122235/README.md)
- Related record: [mcp-server-filesystem-read-text-file-head-tail-quadratic-time-cpu-exhaustion-ghsa-rppc-7pwm-qf4p](../mcp-server-filesystem-read-text-file-head-tail-quadratic-time-cpu-exhaustion-ghsa-rppc-7pwm-qf4p/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. Three repository advisories published by the Model Context Protocol maintainers describe one kind of fault in the allowed-directory check of @modelcontextprotocol/server-filesystem: the name that was checked was not the name the operating system then used. GHSA-4gxg-m5jx-9j57 (2026-10-25, medium) covers a symlink requested in another letter case on a case-insensitive file system; GHSA-7rgq-gccq-qphx (2026-10-25, medium) covers a sibling directory whose name ends in a quote or whitespace character; GHSA-v9mf-5f74-gfqh (2026-12-05, medium) covers an allowed directory whose name is not valid UTF-8. The first two carry the reporters' own test output and name prompt injection as one way to get the tool call made; the third publishes only its title, severity, weakness and version fields. No deployment, exploitation or victim is published. The case is in scope because MCP tool arguments reach file operations outside the directories the server declares as allowed. The boundary is routed to Cn-1 (scope of file tools), as a candidate only. No exact case for these three advisories was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-24) by product, identifier and keyword search; the catalogues' filesystem-server entries (SF-0087 and AIA-0130) describe a different, timed symlink-swap fault, and the search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's controlled test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The allowed-directory check ran on a copy of the path with a trailing quote or space removed, while the file operation used the original path. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-7rgq-gccq-qphx): GHSA-7rgq-gccq-qphx, Root cause, items 1 to 3
- **Reach:** Anyone. The advisory names prompt injection in a document, web page or codebase the model reads as a way to influence the file tool's arguments. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-7rgq-gccq-qphx): GHSA-7rgq-gccq-qphx, final Impact section, first paragraph
- **Impact:** Data or action. The published test got a sibling directory outside the allowed one through validation and read a file from it. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-7rgq-gccq-qphx): GHSA-7rgq-gccq-qphx, Reproduction and Observed output
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-4gxg-m5jx-9j57 — Case-variant path bypasses symlink check and allows creating files outside allowed directories in server-filesystem (published 2026-10-25)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-4gxg-m5jx-9j57)
- [modelcontextprotocol/servers repository security advisory GHSA-7rgq-gccq-qphx — Path traversal via trailing quote/whitespace in validatePath (published 2026-10-25)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-7rgq-gccq-qphx)
- [modelcontextprotocol/servers repository security advisory GHSA-v9mf-5f74-gfqh — filesystem: non-UTF-8 allowed directory resolves to a sibling symlink (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-v9mf-5f74-gfqh)
- [modelcontextprotocol/servers release notes v2.1.0 — security fixes in server-filesystem 2.0.1 (published 2026-10-25)](https://github.com/modelcontextprotocol/servers/releases/tag/v2.1.0)
- [modelcontextprotocol/servers filesystem README at release v2.7.0 (server-filesystem 2.4.2) — directory argument and UTF-8 path rules](https://github.com/modelcontextprotocol/servers/blob/v2.7.0/src/filesystem/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
