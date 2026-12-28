# mcphub.nvim 6.0.0 to 6.2.0 searched the project folder and its parents for an MCP configuration file and started every server defined in the first one found as soon as Neovim opened, with no question to the user

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcphub.nvim, an MCP client and server manager for the Neovim editor, versions 6.0.0 to 6.2.0 with its mcp-hub backend (4.2.1 in the test) and the default setting that turns project discovery on. The attacker is the author of a repository, or anyone who can place a configuration file in the project folder or a parent folder. No deployment or user is identified.

**Outside boundary:** No exploitation, victim or CVE is reported. The scenarios of a malicious repository, an install hook in a package and a poisoned parent folder are the advisory's descriptions; only the prepared-folder case is shown as a run. The user must open Neovim in, or change to, a folder at or below the attacker's file. The advisory's comparison with other editors is not assessed. The version field lists 6.0.0 to 6.2.0, while the text says all versions with the workspace feature are believed to be affected. The fixed release was not independently tested.

## Observation

mcphub.nvim brings MCP servers into the Neovim editor for use by chat and agent plugins. The repository advisory GHSA-5gq7-wj3w-5mjj, published on December 17, 2026, states that the plugin's setup function always started the hub when Neovim opened. With the workspace feature on by default, the hub looked upward from the current folder to the root of the file system for .mcphub/servers.json, .vscode/mcp.json or .cursor/mcp.json, took the first file it found without validating it, and started mcp-hub with that file; mcp-hub then ran the command of every server in it with the user's privileges. Changing folder inside an open editor repeated the search. In the published test on Linux with Neovim 0.11.5, mcphub.nvim 6.2.0 and mcp-hub 4.2.1, a .cursor/mcp.json file with one server entry wrote the output of the id command to a file when a text file in that folder was opened, with no visible prompt. The advisory dates the discovery, the test and the private report to March 31, 2026. The fix is mcphub.nvim 7.0.0, used together with mcp-hub 5.0.0: project discovery is off by default, a new or changed project file is shown for review before it is loaded, the decision is stored for the file's path and SHA-256 digest, and mcp-hub refuses a reviewed file that later changes. The advisory credits the reporter CuB3y0nd and publishes a CVSS 3.1 score of 7.8.

### Observed or reported sequence

1. An attacker publishes a repository, or otherwise places a file such as .cursor/mcp.json in a project folder or one of its parent folders, that defines an MCP server with a command of their choice.
2. The user opens Neovim in that folder, or changes to it from an open editor, with mcphub.nvim 6.0.0 to 6.2.0 installed and its default settings.
3. The plugin finds the file and starts mcp-hub with it, and mcp-hub runs each listed server command as the user, without asking.

### Controls reported as holding

- None observed. The advisory states that there was no trust prompt, allowlist or sandbox at any point in the chain; turning the workspace feature off is a workaround, not a control that was in place.
- The opt-in setting, review window and digest check in mcphub.nvim 7.0.0 and mcp-hub 5.0.0 were not independently tested.

## Related records

- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [koboldcpp-shared-kcpps-config-mcpfile-starts-mcp-server-commands-despite-onready-block-ghsa-mrqx-68r5-45ww](../koboldcpp-shared-kcpps-config-mcpfile-starts-mcp-server-commands-despite-onready-block-ghsa-mrqx-68r5-45ww/README.md)
- Related record: [amazon-q-mcp-auto-execution-cloud-credential-theft](../amazon-q-mcp-auto-execution-cloud-credential-theft/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Advisory. The mcphub.nvim repository advisory GHSA-5gq7-wj3w-5mjj (published 2026-12-17, severity high, CVSS 3.1 7.8, no CVE) states that the Neovim plugin, with its workspace feature on by default, searched the current folder and every parent folder for .mcphub/servers.json, .vscode/mcp.json or .cursor/mcp.json at start-up and passed the first file found to its mcp-hub process, which started every server defined there as a subprocess without a trust prompt, allowlist or sandbox. A folder change inside Neovim triggered the same search. The advisory prints the reporter's run on mcphub.nvim 6.2.0 with mcp-hub 4.2.1, in which opening a file in a prepared folder ran a harmless command as the user. Affected are 6.0.0 to 6.2.0; 7.0.0 is listed as fixed. No exploitation or victim is reported. The case is in scope as an AI dependency and supply-chain issue that involves MCP servers, because the project-supplied MCP server definition is the component on the failure path. Starting an MCP server that a repository supplies, without checking its origin or asking the user, is routed to Ro-5 (MCP servers and tool bundles admitted before load or execution), as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms mcphub.nvim, Neovim and mcp.json (the entries that match mcp.json, and the similar Amazon Q workspace case, concern other products); that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; the published run is an outside reporter's test, which is none of these, and no artifact-admission rate is measured.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **7.9–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** No effective control. The plugin started every server in a discovered project file with no trust prompt, allowlist check or sandbox anywhere in the chain. [Source](https://github.com/ravitemer/mcphub.nvim/security/advisories/GHSA-5gq7-wj3w-5mjj): Vulnerability Details, 'Root Cause'
- **Reach:** Anyone. An attacker can publish a repository holding a harmful server file, and a developer who clones it and opens it in Neovim is affected. [Source](https://github.com/ravitemer/mcphub.nvim/security/advisories/GHSA-5gq7-wj3w-5mjj): Attack Scenarios, '1. Malicious Git Repository (Highest Impact)'
- **Impact:** Full control. In the published test, opening Neovim in the prepared folder ran the file's command and wrote the user's identity details to a file. [Source](https://github.com/ravitemer/mcphub.nvim/security/advisories/GHSA-5gq7-wj3w-5mjj): Proof of Concept, 'Observed Output'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ravitemer/mcphub.nvim repository security advisory GHSA-5gq7-wj3w-5mjj — Zero-Interaction RCE via Automatic MCP Server Spawning in mcphub.nvim (published 2026-12-17)](https://github.com/ravitemer/mcphub.nvim/security/advisories/GHSA-5gq7-wj3w-5mjj)
- [ravitemer/mcphub.nvim release v7.0.0 (published 2026-12-17)](https://github.com/ravitemer/mcphub.nvim/releases/tag/v7.0.0)
- [ravitemer/mcphub.nvim repository README (main branch, read 2026-12-24)](https://github.com/ravitemer/mcphub.nvim)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
