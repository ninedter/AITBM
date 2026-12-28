# MCP reference filesystem server before 2.4.2: directories marked --read-only-dir could still be changed through another letter case, an intermediate symlink with move_file, or a Unicode-equivalent symlink race in create_directory

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: @modelcontextprotocol/server-filesystem before 2.4.2 started with --read-only-dir for at least one directory while other allowed directories stay writable, serving an MCP client and model. The advisories give the affected range as below 2.4.2; the package changelog records the option as added in 2.3.0, so releases without the option have no such protection to bypass. The high-severity item applies to case-insensitive Linux mounts. No deployment, model or MCP client is identified.

**Outside boundary:** These are maintainer repository advisories without technical detail; none lists a CVE identifier, a CVSS vector, exploitation or a victim. Access outside the allowed directories is a different control and is covered by separate records for the same server. The server-wide --read-only mode is not named in the advisories. Whether the letter-case fault affects macOS or Windows is not stated. The fixed release was not independently tested.

## Observation

The Model Context Protocol reference filesystem server can be started with --read-only-dir so that a model may read a directory but not change it, while other directories stay writable. On December 5, 2026 the maintainers published three advisories saying this protection could be bypassed in releases before 2.4.2. GHSA-74fx-4rhc-wgcp, rated high, names a bypass on case-insensitive Linux mounts. GHSA-wvx6-97c6-mr3g, rated medium, names a bypass through move_file and intermediate symlinks. GHSA-xchx-7969-4mm4, rated medium, names a symlink race in create_directory that creates directories inside a read-only directory, using what its title calls an 'NFC twin' (NFC is a Unicode normalization form, under which two differently encoded names can be equal). Each advisory shows a short report header with a commit identifier and states that the technical details, a reproducer and any proposed fix were given to the maintainers. The package changelog records that the option was added in 2.3.0 and that 2.4.2 hardened read-only directory handling. The README shipped with 2.4.2 adds that the check follows the directory itself, not only its path, and that the server keeps each read-only directory open while it runs.

### Observed or reported sequence

1. The server runs with --read-only-dir on a directory that a model may read but should not change, alongside a writable allowed directory.
2. A write tool call names a target by another letter case on a case-insensitive Linux mount, uses move_file with an intermediate symlink, or wins a race on a Unicode-equivalent symlink name in create_directory, as the three advisory titles state.
3. The read-only protection does not stop the call, and the change takes effect inside the read-only directory. The advisories do not publish the underlying mechanism.

### Controls reported as holding

- None observed. The advisories publish no test output. They list 2.4.2 as fixed, and the README recommends making protected directories read-only at the operating-system level as well; neither was independently tested.

## Related records

- Related record: [mcp-filesystem-server-checked-path-differs-from-used-path-letter-case-trailing-quote-non-utf8-ghsa-4gxg-m5jx-9j57](../mcp-filesystem-server-checked-path-differs-from-used-path-letter-case-trailing-quote-non-utf8-ghsa-4gxg-m5jx-9j57/README.md)
- Related record: [mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories](../mcp-filesystem-server-symlink-swap-races-read-move-outside-allowed-directories/README.md)
- Related record: [dbhub-mcp-sqlite-quoted-pragma-name-read-only-bypass-cve-2026-147691](../dbhub-mcp-sqlite-quoted-pragma-name-read-only-bypass-cve-2026-147691/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. Three repository advisories published by the Model Context Protocol maintainers on 2026-12-05 report that the --read-only-dir option of @modelcontextprotocol/server-filesystem, which keeps chosen directories read-only while others stay writable, could be bypassed: GHSA-74fx-4rhc-wgcp (high, CWE-178) on case-insensitive Linux mounts, GHSA-wvx6-97c6-mr3g (medium, CWE-59) through move_file and intermediate symlinks, and GHSA-xchx-7969-4mm4 (medium, CWE-367) through a race on a Unicode-equivalent symlink name in create_directory. All three list versions before 2.4.2 as affected and 2.4.2 as patched. Each publishes only its title, severity, weakness and version fields and says the technical details went to the maintainers, so no mechanism description, test output, deployment, exploitation or victim is public. The case is in scope because MCP write tools reach file operations outside the scope the server was started with. The boundary is routed to Cn-1 (tool permissions on file writes), as a candidate only. No exact case for these advisories was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence, and under the library's scoring rule an advisory without a published reproduction carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.0–7.9** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9 (range 3.0–5.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. The advisory says the --read-only-dir write protection could be bypassed on case-insensitive Linux mounts and classes it as improper handling of letter case. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-74fx-4rhc-wgcp): Title and report header (CWE-178, authz)
- **Reach:** Not stated. The advisory does not say who can deliver the request. It publishes a title, a severity, a weakness class, a commit and version fields, and says that the details went to the maintainers. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-74fx-4rhc-wgcp): Whole advisory body (report header and one sentence); no CVSS vector published
- **Impact:** Data or action. The maintainers confirm that the --read-only-dir protection could be bypassed on case-insensitive Linux mounts before 2.4.2, so a directory marked read-only could still be changed. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-74fx-4rhc-wgcp): Advisory title; affected range \< 2.4.2
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-74fx-4rhc-wgcp — filesystem: --read-only-dir bypass on case-insensitive Linux mounts (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-74fx-4rhc-wgcp)
- [modelcontextprotocol/servers repository security advisory GHSA-wvx6-97c6-mr3g — filesystem: --read-only-dir bypass via move_file and intermediate symlinks (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wvx6-97c6-mr3g)
- [modelcontextprotocol/servers repository security advisory GHSA-xchx-7969-4mm4 — create_directory: NFC-twin symlink race creates dirs in --read-only-dir (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-xchx-7969-4mm4)
- [modelcontextprotocol/servers filesystem README at release v2.7.0 (server-filesystem 2.4.2) — Read-only directories section](https://github.com/modelcontextprotocol/servers/blob/v2.7.0/src/filesystem/README.md)
- [modelcontextprotocol/servers filesystem CHANGELOG at release v2.7.0 — entries 2.3.0 and 2.4.2](https://github.com/modelcontextprotocol/servers/blob/v2.7.0/src/filesystem/CHANGELOG.md)
- [modelcontextprotocol/servers pull request 5816 — fix(filesystem): GHSA-74fx-4rhc-wgcp (merged 2026-12-05)](https://github.com/modelcontextprotocol/servers/pull/5816)
- [modelcontextprotocol/servers pull request 5451 — filesystem: per-directory read-only access with --read-only-dir (merged 2026-11-05)](https://github.com/modelcontextprotocol/servers/pull/5451)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
