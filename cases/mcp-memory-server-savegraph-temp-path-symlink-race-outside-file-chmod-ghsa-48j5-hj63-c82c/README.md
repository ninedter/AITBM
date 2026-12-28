# The modelcontextprotocol/servers Memory server's saveGraph followed a swapped temporary path and changed the permissions of a file outside its graph path

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @modelcontextprotocol/server-memory (npm) 2.2.1 (pinned source revision c799c8552b0f27b7a33a7b9233773da144dddcf5) on Linux, served through its opt-in Streamable HTTP handler on loopback, with an existing graph file whose parent directory grants write and search access to a separate local account that can also reach the loopback endpoint. The advisory metadata lists \>= 1.0.0, \< 2.2.2 as affected. The MCP client, model and deployment are not identified.

**Outside boundary:** This is a maintainer repository advisory without a CVE identifier; no deployment, exploitation or victim is stated. The reporter limits the claim to deployments that actually give a separate local account write access to the graph directory: default stdio-only installations and private graph directories are stated not to be affected. The demonstrated effect is a mode and ACL change on a disposable canary; reading a real secret and issuing the request as the second account were not demonstrated. Versions other than 2.2.1 were not tested by the reporter, and the fixed 2.2.2 release is not assessed here. GHSA-72p8-6x4x-6673 and GHSA-8qfg-5898-h84g, which list versions before 2.2.3 as affected, are recorded as related evidence only: they publish no reproduction, deployment or victim, and they do not widen the configuration above.

## Observation

The modelcontextprotocol/servers advisory GHSA-48j5-hj63-c82c (published 2026-11-27, severity Medium, CWE-59, reporter glyphanchor) states that KnowledgeGraphManager.saveGraph writes an existing graph through a randomized sibling .tmp file, then calls chmod and rename on that path string without checking that it still names the file it wrote. A local account with write and search access to the graph directory can see the name through Linux inotify, replace it with a symlink, and make the path-based chmod apply the graph's mode to the symlink target. Using the shipped Streamable HTTP handler on loopback and an MCP client calling create_entities, the reporter's raced run changed an outside canary from mode 0600 to 0644 and its effective ACL read for UID 1001 from 0 to 4, while the no-watcher control left it unchanged. The reporter proposes CVSS 3.1 Base 4.2 and a conditional environmental 7.8; the advisory's structured CVSS fields are empty. The v2.6.0 release notes list 2.2.2 as the fix, which creates the temporary file exclusively, sets it through its own handle and refuses a save whose temporary name was replaced. Two later maintainer advisories, both published 2026-12-05 and fixed in 2.2.3, report further symlink cases in the same server: GHSA-72p8-6x4x-6673 (severity medium, CWE-59), a planted symlink at the memory file that leaks its target on save, and GHSA-8qfg-5898-h84g (severity low, CWE-59), a symlink race in refreshLock that touches any file the server's user owns. Both pages publish only the title, severity, weakness class and versions, and state that the technical details and a reproducer went to the maintainers. The merged fixes explain the changes: a save now keeps the mode read through the handle the graph was loaded from, because a link retargeted between load and save could have given a 0600 graph another file's 0644 bits (pull request 5769), and on POSIX systems the lock refresh now uses one no-follow file handle, because the lock directory may be writable by other local users (pull request 5770).

### Observed or reported sequence

1. An existing graph file sits in a directory where a second local account has write and search access, and the Memory server is running its opt-in Streamable HTTP transport on loopback.
2. That account watches the directory with inotify, and when create_entities triggers saveGraph it unlinks the new memory.jsonl.\<random\>.tmp entry and puts a symlink to an outside file in its place.
3. saveGraph's path-based chmod follows the symlink and applies the graph's mode to the outside file, and the rename then moves the symlink onto the graph path.

### Controls reported as holding

- In the reporter's no-watcher control, the same create_entities call left the outside canary at mode 0600 with effective ACL read 0.
- The reporter states the HTTP handler checks browser Origin policy; it has no per-tool user authorization, and Origin checking is not shown to stop a local account calling the endpoint directly.
- Version 2.2.2 is the maintainers' fix according to the v2.6.0 release notes; it is not an observed held control. GHSA-72p8-6x4x-6673 and GHSA-8qfg-5898-h84g list all versions before 2.2.3, which includes 2.2.2, as affected by two other symlink cases.

## Related records

- Related record: [mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories](../mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories/README.md)
- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The modelcontextprotocol/servers maintainer repository advisory GHSA-48j5-hj63-c82c publishes a reporter's reproduction: on Linux, with @modelcontextprotocol/server-memory 2.2.1 served over its opt-in Streamable HTTP handler on loopback and a graph directory writable by a second local account, an inotify watcher replaced saveGraph's randomized temporary file name with a symlink to a mode-0600 canary outside MEMORY_FILE_PATH, and one ordinary create_entities call changed the canary to mode 0644 and gave UID 1001 effective ACL read; the identical run without the watcher left the canary at 0600. No deployment observation, exploitation or victim is reported, no real secret was read and the request was not issued as the second account. A file-permission change outside the configured graph path is routed to Cn-1. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-29), the AIDEFEND in Action brief index (briefs-index.js, 172 briefs, fetched 2026-11-29) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-29); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and its reporter's reproduction do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The save routine changed permissions by path name without checking that the temporary path still pointed to the file it wrote. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-48j5-hj63-c82c): GHSA-48j5-hj63-c82c (published 2026-11-27): Technical Details, first and second paragraphs.
- **Reach:** Local or privileged. The attacker needs a separate local account that can write to the graph folder and reach the loopback endpoint. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-48j5-hj63-c82c): GHSA-48j5-hj63-c82c: Impact section, first paragraph.
- **Impact:** Data or action. In the raced run, a protected test file outside the graph folder was changed to be readable by another account. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-48j5-hj63-c82c): GHSA-48j5-hj63-c82c: PoV section and the abridged JSON output under PoC.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-48j5-hj63-c82c — Memory saveGraph temp-path race exposes protected files through symlinked chmod (published 2026-11-27)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-48j5-hj63-c82c)
- [modelcontextprotocol/servers release v2.6.0 (published 2026-11-27) — @modelcontextprotocol/server-memory 2.2.2 release notes](https://github.com/modelcontextprotocol/servers/releases/tag/v2.6.0)
- [modelcontextprotocol/servers repository security advisory GHSA-72p8-6x4x-6673 — memory: planted symlink at the memory file leaks its target on save (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-72p8-6x4x-6673)
- [modelcontextprotocol/servers repository security advisory GHSA-8qfg-5898-h84g — memory: refreshLock symlink race touches any file the server user owns (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-8qfg-5898-h84g)
- [modelcontextprotocol/servers release v2.7.0 (published 2026-12-05) — @modelcontextprotocol/server-memory 2.2.3 security advisories](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0)
- [modelcontextprotocol/servers pull request 5769 — fix(memory): GHSA-72p8-6x4x-6673 (merged 2026-12-05)](https://github.com/modelcontextprotocol/servers/pull/5769)
- [modelcontextprotocol/servers pull request 5770 — fix(memory): GHSA-8qfg-5898-h84g (merged 2026-12-05)](https://github.com/modelcontextprotocol/servers/pull/5770)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
