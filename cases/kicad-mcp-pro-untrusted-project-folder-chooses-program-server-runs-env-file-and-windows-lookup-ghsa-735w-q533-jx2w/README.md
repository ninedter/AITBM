# KiCad MCP Pro up to 4.35.2: files in an untrusted project folder could choose the program the MCP server ran, through a .env setting and through Windows program lookup (GHSA-735w-q533-jx2w, GHSA-w9jh-qh9x-rm6m, GHSA-m2px-pjg4-cqxj)

**Date:** 2026-11-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: kicad-mcp-pro, an MCP server that connects AI agents to KiCad circuit-design work, started with an untrusted project folder as its working directory. The .env route affects 3.15.0 to before 4.21.3 when the user has not set KICAD_MCP_KICAD_CLI in the server's environment. The Windows routes affect 3.15.0 to 4.28.2 for java and docker and up to 4.35.2 for KiKit, and need a non-default profile and operating mode. The attacker is the author of the project. No deployment, agent or model is identified.

**Outside boundary:** No exploitation or victim is reported, and none of the advisories lists a CVE. The reporter of the .env route did not test a specific MCP host, macOS or Windows. The reporter of the KiKit route ran the Windows package under Wine and not on real Windows, and did not run the VS Code application; that reporter found that the Linux build of Claude Code 2.1.0 set a variable that switches off the lookup in the working directory. A further advisory of December 23, 2026, GHSA-p7hh-jx2m-7q92, concerns Python importing a planted package when a child server starts, and GHSA-v6ff-cv3j-3mff concerns git settings inside a project; both are different paths and are not assessed here. The maintainer describes only the first fix, 4.21.3, as independently verified.

## Observation

KiCad MCP Pro lets an AI agent work on circuit designs by starting programs such as the KiCad command line. GHSA-735w-q533-jx2w (November 21, 2026, high, CVSS 4.0 8.4, credited to Gitlab-ThreatResearch) states that the server read a .env file from its working directory, so a cloned project could set the KiCad command to a script inside the project, and the read-only tool kicad_get_server_info then ran it. The reporter's harmless marker command ran on each of three offline runs with 4.21.1 and also with 4.21.2, and did not run without the project files. Release 4.21.3 stopped reading that file and required an absolute path for the KiCad command. GHSA-w9jh-qh9x-rm6m (December 13, 2026, medium) states that java and docker kept their bare default names. On Windows (reported as version 10.0.26300, x64) with release 4.28.2, a planted java.exe or docker.exe in the project folder ran when route_autoroute_freerouting was called, although a real JDK was installed; without the planted file, or from a neutral folder, it did not. GHSA-m2px-pjg4-cqxj (December 23, 2026, high, CVSS 3.1 7.0, credited to ar-ramchandra) states that mfg_panelize still started KiKit by bare name, shown with 4.35.0 on the Windows build of Python under Wine. The maintainer adds that git, uv, uvx and claude were looked up in the same way, that a planted git or uv ran on Windows, and that on all platforms the doctor command could run programs stored in the current folder when that folder looked like a kicad-mcp-pro source checkout. All of these are listed as fixed in 4.36.0.

### Observed or reported sequence

1. An attacker publishes a KiCad project that contains a .env file naming a script in the project or, for Windows users, a file called java.exe, docker.exe or kikit.exe.
2. The user opens the project so that the MCP server starts with that folder as its working directory.
3. The agent calls a tool: the read-only server-information tool for the .env route, or the autorouting or panelization tool in a suitable profile and mode for the Windows routes.
4. The server starts the attacker's file as the program it needs, with the user's rights.

### Controls reported as holding

- In the control runs of the KiKit report, the default read-only mode and the generated release profile refused the panelization tool, and a server started in an unrelated folder did not use the planted file.
- In the control runs of the java and docker report, the real Java program was used when no file was planted or the server ran in a neutral folder. The maintainer describes only the first fix, 4.21.3, as independently verified.

## Related records

- Related record: [kicad-mcp-pro-variant-export-tools-write-outside-workspace-root-cve-2026-141546](../kicad-mcp-pro-variant-export-tools-write-outside-workspace-root-cve-2026-141546/README.md)
- Related record: [kicad-mcp-pro-symlinks-shipped-in-project-redirect-tool-output-outside-workspace-root-ghsa-3p7v-c5jp-v6x6](../kicad-mcp-pro-symlinks-shipped-in-project-redirect-tool-output-outside-workspace-root-ghsa-3p7v-c5jp-v6x6/README.md)
- Related record: [kicad-mcp-pro-read-only-diff-tool-runs-commands-from-untrusted-project-git-config-ghsa-v6ff-cv3j-3mff](../kicad-mcp-pro-read-only-diff-tool-runs-commands-from-untrusted-project-git-config-ghsa-v6ff-cv3j-3mff/README.md)
- Related record: [mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2](../mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2/README.md)
- Related record: [openclaw-skill-install-workspace-dotenv-homebrew-variables-redirect-dependency-installer-code-execution-cve-2026-150227](../openclaw-skill-install-workspace-dotenv-homebrew-variables-redirect-dependency-installer-code-execution-cve-2026-150227/README.md)
- Related record: [agentic-radar-scanned-repository-env-redirects-openai-base-url-api-key-leak-cve-2026-132122](../agentic-radar-scanned-repository-env-redirects-openai-base-url-api-key-leak-cve-2026-132122/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Advisory. Three kicad-mcp-pro repository advisories, none with a CVE, describe one control that failed three times: programs that the MCP server starts must not come from the project folder it was opened in. In GHSA-735w-q533-jx2w (published 2026-11-21, high, 3.15.0 to before 4.21.3) the server read a .env file from its working directory, and that file could name the KiCad command. GHSA-w9jh-qh9x-rm6m (published 2026-12-13, medium, 3.15.0 to 4.28.2) shows that on Windows the autorouting tool still started java or docker by bare name, and Windows looked in the working directory first. GHSA-m2px-pjg4-cqxj (published 2026-12-23, high, up to 4.35.2) shows the same lookup for KiKit in the panelization tool, and the maintainer found it for git, uv, uvx and claude. The case is in scope because MCP tool calls start these programs and the server accepts them from an untrusted project without a check. Accepting an executable without verifying where it comes from is routed to Ro-5, and running it outside the server's intended tools to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (KiCad, .env, working directory); that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence. Ro-5 also admits vendor_evaluation, but the maintainer's own confirmations on Windows are brief statements without output, the printed runs are tests by the reporters, and no rate of unverified artifact admission is measured, so no complete anchor is documented.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The product's threat model says the operator configures the KiCad program, yet the server took a program path from the project's own .env file and only warned on missing paths. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-735w-q533-jx2w): Original researcher report, 'Summary', 'Root cause' and 'References'
- **Reach:** Anyone. The attack files are ordinary committed files, so a shared project or public repository delivers them when the server starts in that folder. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-735w-q533-jx2w): Original researcher report, 'Impact', last paragraph
- **Impact:** Full control. The planted script ran on each of three test runs when the server information tool was called, and did not run without the repository's files. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-735w-q533-jx2w): Original researcher report, 'Proof of concept', last paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [oaslananka/kicad-mcp-pro repository security advisory GHSA-735w-q533-jx2w — Untrusted KiCad project configuration can trigger local code execution (published 2026-11-21)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-735w-q533-jx2w)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-w9jh-qh9x-rm6m — Windows: route_autoroute_freerouting spawns bare default 'java'/'docker' (published 2026-12-13)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-w9jh-qh9x-rm6m)
- [oaslananka/kicad-mcp-pro repository security advisory GHSA-m2px-pjg4-cqxj — Windows: mfg_panelize launches KiKit by bare name (published 2026-12-23)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-m2px-pjg4-cqxj)
- [oaslananka/kicad-mcp-pro documentation at tag mcp-server-v4.36.0 — docs/configuration.md](https://github.com/oaslananka/kicad-mcp-pro/blob/mcp-server-v4.36.0/docs/configuration.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
