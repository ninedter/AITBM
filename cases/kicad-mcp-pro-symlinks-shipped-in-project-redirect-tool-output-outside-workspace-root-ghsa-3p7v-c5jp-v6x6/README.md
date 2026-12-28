# KiCad MCP Pro up to 4.35.0: tools wrote through symbolic links shipped in an untrusted project and overwrote files outside the workspace folder (nine advisories from GHSA-3p7v-c5jp-v6x6 to GHSA-5cjj-jjq8-2rrr)

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: kicad-mcp-pro, an MCP server that connects AI agents to KiCad circuit-design work, up to 4.35.0, with KICAD_MCP_WORKSPACE_ROOT set and an untrusted project opened that contains symbolic links under output names the server uses. Affected ranges differ by advisory, from 3.13.0 to 4.26.1 for the first to 4.35.0 and earlier for the last. The electrical-rules check was exposed in the default profile and read-only mode, and the maintainer states that the rules-export tool is also allowed in read-only mode; most other tools need a wider profile or a write or manufacturing mode. No deployment, agent or model is identified.

**Outside boundary:** No exploitation or victim is reported. GHSA-3p7v-c5jp-v6x6 also shows a read effect: with a malformed board, the text of a linked file outside the workspace was returned to the user's own MCP client; sending it to an attacker was not demonstrated. The replacement of a file inside the project, such as .git/config, described in GHSA-q9gf-qvq3-fx56 stays inside the project, although that advisory says it could make a later git command run the attacker's program. Tool arguments that contain a path are covered by the separate record for CVE-2026-141546. GHSA-x636-4cx8-qg64 (September 28, 2026) concerns links among the project's own design files that the server opens as input and is not assessed here. The fixed releases were not independently tested.

## Observation

KiCad MCP Pro promises to keep an AI agent's reads and writes inside a workspace folder. GHSA-3p7v-c5jp-v6x6 (December 3, 2026, medium) showed that a project could ship output/board_stats.txt as a symbolic link, so that get_board_stats replaced a file outside the workspace and, with a malformed board, returned the text of the linked file. GHSA-w265-gpx3-297m (December 9, medium, fixed in 4.28.1) showed the same for the electrical-rules check in the default profile and read-only mode, where merely reading the resource kicad://erc/latest was enough, and for the netlist used for board transfer, through a tool that is outside the default profile and was tested with the full profile, still in read-only mode. Three advisories of December 19 (high, fixed in 4.32.2) describe, from code review, the design-intent file (GHSA-mj66-vqxj-qhhj), the autorouter's filtered copy (GHSA-2v6f-rvwg-5mx7) and the simulation files (GHSA-299h-9pxg-vx3r); in the last two the project also controls much of the written text. GHSA-7x7m-cc3h-rx84 (December 21, high, fixed in 4.33.1) covers the test-point tool, and its test replaced a stand-in SSH authorized_keys file. GHSA-q9gf-qvq3-fx56 (December 21, medium, fixed in 4.34.0) covers the symbol library tools. GHSA-rc25-pjr3-2pxf (December 22, high, fixed in 4.35.0) covers the release manifest: a file name containing a line break added a shell line to an overwritten stand-in start-up file, and the line ran when the file was loaded. GHSA-5cjj-jjq8-2rrr (December 22, high, fixed in 4.35.1) covers default locations for renders, footprints, placement files and board backups, each reproduced through a real tool call. The first advisory leaves its patched-version field empty; GHSA-w265-gpx3-297m names commit 559776a3 of December 3 as its fix. The last advisory says that a project check now fails when a module adds an unreviewed direct file write.

### Observed or reported sequence

1. An attacker publishes a KiCad project that contains a symbolic link under a name the server writes to, such as output/erc_report.json, pointing to a file outside the project. Git keeps such links when the project is cloned.
2. The user opens the project with the MCP server, and the agent calls an ordinary tool such as an electrical-rules check, a simulation or a render.
3. The server confirms that the output folder is inside the workspace but does not check the link, and the write replaces or creates the file the link points to, with the user's rights.
4. In some tools the project also decides part of the written text; one test turned this into a command that ran when a stand-in start-up file was loaded.

### Controls reported as holding

- In the second reporter's run on 4.27.1, the already corrected board-statistics tool refused the link and the design-rules check removed it before writing, so the outside file stayed unchanged; the same run overwrote it through the tools that had no such check.
- The advisories list successive fixes up to 4.35.1; none was independently tested.

## Related records

- Related record: [kicad-mcp-pro-variant-export-tools-write-outside-workspace-root-cve-2026-141546](../kicad-mcp-pro-variant-export-tools-write-outside-workspace-root-cve-2026-141546/README.md)
- Related record: [kicad-mcp-pro-untrusted-project-folder-chooses-program-server-runs-env-file-and-windows-lookup-ghsa-735w-q533-jx2w](../kicad-mcp-pro-untrusted-project-folder-chooses-program-server-runs-env-file-and-windows-lookup-ghsa-735w-q533-jx2w/README.md)
- Related record: [amazon-q-developer-language-servers-symlink-write-outside-workspace-ghostapproval-cve-2026-12958](../amazon-q-developer-language-servers-symlink-write-outside-workspace-ghostapproval-cve-2026-12958/README.md)
- Related record: [mcp-workspace-absolute-paths-and-in-project-symlinks-escape-project-dir-read-write-delete-cve-2026-158812](../mcp-workspace-absolute-paths-and-in-project-symlinks-escape-project-dir-read-write-delete-cve-2026-158812/README.md)
- Related record: [skilleton-skill-install-copies-committed-symlinks-agent-reads-files-outside-skill-directory-cve-2026-102336](../skilleton-skill-install-copies-committed-symlinks-agent-reads-files-outside-skill-directory-cve-2026-102336/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. Nine kicad-mcp-pro repository advisories published from December 3 to December 22, 2026, none with a CVE, describe one control that failed in many tools. The server confines its output folder to the workspace but did not check whether the output file, or a folder on the way to it, was a symbolic link that came with the project. A project from an untrusted author could therefore ship a link under a fixed output name, and a normal tool call overwrote the file it pointed to, outside KICAD_MCP_WORKSPACE_ROOT. The nine advisories have the same cause and the same attacker, the author of the project. They differ in the tool, the operating mode needed, how far the attacker controls the written text, and the evidence: six print or describe test runs, and three (GHSA-mj66-vqxj-qhhj, GHSA-2v6f-rvwg-5mx7 and GHSA-299h-9pxg-vx3r) rest on code review. The case is in scope because MCP tools write files outside the server's declared scope. The case is routed to Cn-1, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (KiCad, symlink, symbolic link); that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with the reporters' and the maintainer's own test runs do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The project documents a workspace boundary and has a helper that refuses symlinked outputs, but the release manifest writers did not use it and only the directory was checked. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-rc25-pjr3-2pxf): 'Threat model and boundary', Project boundary item; 'Details'
- **Reach:** Anyone. Anyone who supplies a KiCad project, for example in a git repository the victim clones and opens, can commit the links, and no access to the victim's system is needed. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-rc25-pjr3-2pxf): 'Summary'; 'Notes', PR:N item
- **Impact:** Full control. In the test a manifest write replaced a stand-in startup file outside the workspace, and the attacker's injected line ran when that file was sourced. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-rc25-pjr3-2pxf): 'Proof of concept', Output, Claims 1 and 3
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [oaslananka/kicad-mcp-pro repository security advisory GHSA-3p7v-c5jp-v6x6 — Board stats output symlink crosses configured workspace read/write boundary (published 2026-12-03)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-3p7v-c5jp-v6x6)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-w265-gpx3-297m — Out-of-workspace file overwrite via committed output/erc_report.json and output/pcb_sync.net symlinks in read-only validation tools (published 2026-12-09)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-w265-gpx3-297m)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-mj66-vqxj-qhhj — Design-spec persistence writes .kicad-mcp/project_spec.json through a committed symlink (published 2026-12-19)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-mj66-vqxj-qhhj)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-2v6f-rvwg-5mx7 — route_autoroute_freerouting exclude_nets writes \<stem\>.excluded.dsn through a committed symlink (published 2026-12-19)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-2v6f-rvwg-5mx7)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-299h-9pxg-vx3r — Simulation tools write simulation_input.cir / exported_netlist.cir / channel_input.cir through committed symlinks (published 2026-12-19)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-299h-9pxg-vx3r)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-7x7m-cc3h-rx84 — pcb_add_test_point writes .kicad-mcp/test_points.json through a committed symlink (published 2026-12-21)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-7x7m-cc3h-rx84)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-q9gf-qvq3-fx56 — lib_create_custom_symbol follows project symlinks and writes outside the workspace root (published 2026-12-21)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-q9gf-qvq3-fx56)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-rc25-pjr3-2pxf — Release manifest/evidence writers follow committed symlinks in output/, and newline filenames inject lines into MANIFEST.txt (published 2026-12-22)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-rc25-pjr3-2pxf)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-5cjj-jjq8-2rrr — Default output locations follow committed symlinks and write outside the workspace (published 2026-12-22)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-5cjj-jjq8-2rrr)
- [oaslananka/kicad-mcp-pro commit 559776a3 — fix(security): harden export output destinations (2026-12-03)](https://github.com/oaslananka/kicad-mcp-pro/commit/559776a31500f94be851d3a813d650beb007e98f)
- [oaslananka/kicad-mcp-pro pull request 2212 — fix(security): refuse committed symlinks in design-spec, freerouting and simulation writers (merged 2026-12-19)](https://github.com/oaslananka/kicad-mcp-pro/pull/2212)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
