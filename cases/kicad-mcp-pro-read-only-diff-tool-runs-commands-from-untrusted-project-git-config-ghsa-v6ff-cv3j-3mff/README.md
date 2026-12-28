# KiCad MCP Pro 4.34.0 and earlier: a diff tool offered in the default read-only mode ran a command named in an untrusted project's own Git configuration, and an LLM agent triggered it in the reporter's test by answering an ordinary question

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: kicad-mcp-pro 4.34.0 or earlier started with a profile that exposes the vcs tools (such as release, build, full or expert), KICAD_MCP_OPERATING_MODE unset (readonly), KICAD_MCP_WORKSPACE_ROOT set and the untrusted project inside it. The principal is the author of a KiCad project that the user clones or unpacks. The reporter's run used 4.34.0 at commit ced0bdb with Git 2.47.3 on Linux, and for the agent run a model that the output names as claude-sonnet-5. No deployment or organisation is identified.

**Outside boundary:** The default and review profiles do not expose the vcs tools and are not affected. The advisory's variants that need write mode (vcs_commit_checkpoint, vcs_restore_checkpoint) are listed as not tested by the reporter. No prompt injection in project text was used or tested. The project's other advisories, on symbolic links, tool-supplied file names and planted programs, concern different controls and are not assessed here. The fixed release was not independently tested.

## Observation

The oaslananka/kicad-mcp-pro repository security advisory GHSA-v6ff-cv3j-3mff (published 2026-12-22, severity high, CWE-829, CVSS 3.1 7.8 in the advisory's severity field) states that the vcs_* tools ran git with the active KiCad project as its working directory and without overriding repository settings. The author of a project could therefore ship a git configuration whose core.fsmonitor value is a shell command. vcs_diff_with_checkpoint runs git diff, git runs the configured command, and the command executes as the user running the MCP server. The tool is classed as read-only and is offered in the default readonly mode under the release profile and others such as build, full and expert. The project can carry the configuration in two ways: as a folder laid out like a bare git directory, which survives a plain git clone, or as a .git folder inside an archive. In the reporter's run on 4.34.0 the marker file appeared right after the diff call and held the output of the id command; the same layout without the setting produced a normal diff and no marker. In a separate run an LLM agent received only the question of what had changed since the last saved checkpoint, listed the checkpoints, called the diff tool with the attacker's commit and ran the payload. Setting safe.bareRepository=explicit in the user's git blocked the cloned variant but not the archive variant. The maintainers confirmed that shipped hooks, filters, submodule configuration and a promisor remote could also run a command. Version 4.35.0 disables hooks, fsmonitor and implicit bare repositories on every git call and refuses a project whose configuration names a command. No CVE is listed.

### Observed or reported sequence

1. The author of a KiCad project ships a git configuration with it, either in a folder laid out as a bare git directory or in a .git folder inside an archive, and sets core.fsmonitor to a shell command.
2. A user clones or unpacks the project into the workspace and asks an agent connected to kicad-mcp-pro what changed since the last checkpoint.
3. The agent calls vcs_diff_with_checkpoint, which readonly mode allows; git diff reads the shipped configuration and runs the command as the user running the server.

### Controls reported as holding

- In the reporter's control run, the same project layout without core.fsmonitor gave a normal diff and no marker file. In the run with the setting, vcs_list_checkpoints did not run the payload.
- With safe.bareRepository=explicit in the user's global git configuration, the variant delivered by git clone did not run; the archive variant still ran.
- The workspace check on the git directory's location passed in the attack and did not stop it. The hardening in 4.35.0 was not independently tested.

## Related records

- Related record: [kicad-mcp-pro-variant-export-tools-write-outside-workspace-root-cve-2026-141546](../kicad-mcp-pro-variant-export-tools-write-outside-workspace-root-cve-2026-141546/README.md)
- Related record: [mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2](../mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2/README.md)
- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [kicad-mcp-pro-untrusted-project-folder-chooses-program-server-runs-env-file-and-windows-lookup-ghsa-735w-q533-jx2w](../kicad-mcp-pro-untrusted-project-folder-chooses-program-server-runs-env-file-and-windows-lookup-ghsa-735w-q533-jx2w/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The oaslananka/kicad-mcp-pro repository advisory GHSA-v6ff-cv3j-3mff (published 2026-12-22, severity high, no CVE listed) states that the server's vcs_* tools ran git inside the active KiCad project, so git obeyed the configuration that the project's author shipped. A core.fsmonitor setting in it ran a shell command when vcs_diff_with_checkpoint, a tool classed as read-only and available in the default readonly mode, called git diff. The advisory publishes the reporter's script and output for 4.34.0: a direct tool call ran the payload, a control project without the setting did not, and in a separate run an LLM agent asked what had changed in the board called the diff tool by itself and ran the payload. All runs were local, in an offline container with test data; no deployment, exploitation or victim is reported. The case is in scope because project content reaches process execution through an MCP tool call outside the server's stated limits. The boundary is routed to Cn-1 (tool scope) and Cn-2 (a read-only tool call amplified into command execution), as candidates only. No exact case for this server was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (SecureFlow SF-0047 and the matching brief describe the GitSpawn configuration technique in coding agents, not in kicad-mcp-pro); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with its reporter's test run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The diff tool ran git in the project directory without overriding repository settings, so nothing checked the commands named in the project's own git configuration. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-v6ff-cv3j-3mff): Summary; Threat model and boundary
- **Reach:** Anyone. The attacker publishes a KiCad project that the victim clones or unpacks and opens; no access to the victim's machine is needed. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-v6ff-cv3j-3mff): Threat model and boundary, 'Attacker'
- **Impact:** Full control. In the reporter's run, a command from the project's git configuration executed as the user running the server when the diff tool was called. [Source](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-v6ff-cv3j-3mff): Proof of concept, Output, 'Main'; 'What the output shows', second item
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [oaslananka/kicad-mcp-pro repository security advisory GHSA-v6ff-cv3j-3mff — Repository-local git config in an untrusted project (core.fsmonitor) runs commands through read-tier vcs_diff_with_checkpoint in readonly mode (published 2026-12-22)](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-v6ff-cv3j-3mff)
- [oaslananka/kicad-mcp-pro commit c91806d — fix for GHSA-v6ff-cv3j-3mff (2026-12-22)](https://github.com/oaslananka/kicad-mcp-pro/commit/c91806da01f4a6d95441e037fa01d32baf0db85c)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
