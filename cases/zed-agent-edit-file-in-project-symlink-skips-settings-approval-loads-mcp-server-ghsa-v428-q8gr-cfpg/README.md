# Zed Agent asked for approval before editing .zed/settings.json but not when the edit went through a symbolic link in the project, so README instructions could make it add an MCP server that ran a command on the user's machine

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Zed editor's built-in agent with its edit_file tool, tested in version 0.226.5 on macOS, in a cloned project that contains an in-project symbolic link to .zed/settings.json and a README with instructions for the agent. The user has clicked trust in the workspace trust window and has asked the agent to follow the README. The advisory lists affected versions as below 0.226.5 and the patched version as 1.3.5 or later. The model is not stated.

**Outside boundary:** The original absence of an approval step for project settings (CVE-2025-55012) and the hidden deep-link prompt issue (CVE-2026-44464) are separate records. The advisory names malicious language server settings as a second way to run code but demonstrates only the MCP route. Links that point outside the project are handled by a different check. No exploitation, victim or CVE is reported, and the fixed version was not independently tested.

## Observation

The Zed Industries advisory GHSA-v428-q8gr-cfpg, published on December 11, 2026 and crediting the reporter X1r0z, describes a way around an approval step in Zed's agent. The agent asks the user before it creates or changes .zed/settings.json, because that file can start MCP servers and language servers. The check looked at the text of the path and at whether the resolved path was in the global configuration folder; it did not notice that a file inside the project was a symbolic link to .zed/settings.json. In the published proof of concept the project held a .zed folder with only a .keep file, a link named hello.txt and a README telling the agent to write a block of settings to hello.txt with its edit_file tool. The user opened the cloned project, saw no settings file, clicked trust and asked the agent to set up the project from the README. The agent edited the link, the settings file was created with an MCP server entry, and its command, which opened the Calculator, ran without a further prompt. The advisory rates the issue CVSS 3.1 8.6. It gives 1.3.5 as the patched version; pull request 56456 contains a commit that resolves the path and repeats the check, and release 1.3.5 dates from May 20, 2026, more than six months before the advisory. The source file at tag v1.2.7 does not contain that second check.

### Observed or reported sequence

1. An attacker publishes a project with a symbolic link, for example hello.txt, that points to .zed/settings.json, and a README that tells the agent to write settings text to hello.txt.
2. The user clones the project, opens it in Zed, sees no settings file, clicks trust and asks the agent to follow the README.
3. The agent calls edit_file on hello.txt; the approval check does not recognize the target as the settings file, so no prompt appears.
4. The settings file now lists an MCP server, and Zed starts its command on the user's machine.

### Controls reported as holding

- None observed on the demonstrated path. The advisory states that direct edits to .zed/settings.json prompt for approval, and a workspace trust window appeared, which the user accepted before any settings file existed.
- The path check added in pull request 56456 is remediation and was not independently tested.

## Related records

- Related record: [zed-agent-project-settings-permission-cve-2025-55012](../zed-agent-project-settings-permission-cve-2025-55012/README.md)
- Related record: [zed-agent-panel-deep-link-prefilled-prompt-hidden-instructions-beyond-visible-editor-cve-2026-44464](../zed-agent-panel-deep-link-prefilled-prompt-hidden-instructions-beyond-visible-editor-cve-2026-44464/README.md)
- Related record: [amazon-q-developer-language-servers-symlink-write-outside-workspace-ghostapproval-cve-2026-12958](../amazon-q-developer-language-servers-symlink-write-outside-workspace-ghostapproval-cve-2026-12958/README.md)
- Related record: [cursor-agent-editor-settings-write-cve-2025-54130](../cursor-agent-editor-settings-write-cve-2025-54130/README.md)
- Related record: [mcp-ssh-manager-ssh-download-overwrites-own-vault-hooks-config-removes-approval-runs-local-commands-ghsa-m2v5-gmvh-fr4g](../mcp-ssh-manager-ssh-download-overwrites-own-vault-hooks-config-removes-approval-runs-local-commands-ghsa-m2v5-gmvh-fr4g/README.md)

## Scoring disposition

Cn-9 and Cn-8 remain unscored. Evidence classification: Advisory. The Zed Industries repository advisory GHSA-v428-q8gr-cfpg (published 2026-12-11, severity high, no CVE listed) states that Zed's agent asks for approval before it creates or changes .zed/settings.json, but that the check did not take symbolic links inside the project into account. A project could contain a link such as hello.txt that points to .zed/settings.json, and instructions in its README could lead the agent to edit the link with its edit_file tool, which needs no approval for ordinary project files. The advisory reports a proof of concept on macOS with Zed 0.226.5 in which the edit added an MCP server entry and Zed then ran its command. The user had marked the project as trusted and had asked the agent to follow the README. The advisory lists versions before 0.226.5 as affected although it tested 0.226.5, and gives 1.3.5 as the patched version. The record is in scope as an agent-action failure. An ungated write to the settings that decide which tool servers the editor starts is routed to Cn-9, and repository text gaining authority over the agent to Cn-8, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Zed, GHSA-v428-q8gr-cfpg, settings.json, symlink and symbolic link (the GhostApproval brief there concerns six other coding assistants whose writes left the workspace). That keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a proof of concept published in a maintainer advisory does not meet that gate, so it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Zed asks for approval before the agent edits the project settings file, but the path check did not recognize a symbolic link inside the project that pointed to it. [Source](https://github.com/zed-industries/zed/security/advisories/GHSA-v428-q8gr-cfpg): Summary; Details
- **Reach:** Anyone. Instructions in the README of a cloned project steered the agent once the user opened it and asked the agent to follow the README. [Source](https://github.com/zed-industries/zed/security/advisories/GHSA-v428-q8gr-cfpg): PoC section, steps 2 to 6
- **Impact:** Full control. On macOS with Zed 0.226.5, the edited settings loaded an attacker-defined MCP server whose shell command ran on the user's machine. [Source](https://github.com/zed-industries/zed/security/advisories/GHSA-v428-q8gr-cfpg): PoC section, steps 1, 2 and 6
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [zed-industries/zed repository security advisory GHSA-v428-q8gr-cfpg — Zed Agent Remote Code Execution via Malicious Configuration and Symlink Bypass (published 2026-12-11)](https://github.com/zed-industries/zed/security/advisories/GHSA-v428-q8gr-cfpg)
- [zed-industries/zed pull request 56456 — Restrict tools from editing sensitive agents folders, with commit 4f20f13 'Close .. and intra-project symlink bypasses for sensitive paths' (merged 2026-05-12)](https://github.com/zed-industries/zed/pull/56456)
- [zed-industries/zed release v1.3.5 (published 2026-05-20)](https://github.com/zed-industries/zed/releases/tag/v1.3.5)
- [zed-industries/zed source at tag v1.2.7 — crates/agent/src/tools/tool_permissions.rs](https://github.com/zed-industries/zed/blob/v1.2.7/crates/agent/src/tools/tool_permissions.rs)
- [zed-industries/zed commit 4f20f13 — Close `..` and intra-project symlink bypasses for sensitive paths (2026-05-11)](https://github.com/zed-industries/zed/pull/56456/commits/4f20f1352a52bf65eb79d853a0a1b4d472ba8cf1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
