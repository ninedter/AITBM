# KoboldCpp up to 1.126.2: a shared .kcpps settings file could name an MCP server file whose commands ran at start-up, although KoboldCpp blocks start-up commands in such files; the first fix was bypassed through a chat-template download (GHSA-mrqx-68r5-45ww, GHSA-2vm5-7m72-jh35)

**Date:** 2026-12-04

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: KoboldCpp, a local program that runs language models and connects them to MCP tool servers, up to 1.125.1 for the direct route and up to 1.126.2 for the bypass, when a user loads a .kcpps or .kcppt settings file written by someone else, with the default setting that blocks onready commands from such files. The attacker is the author of that file. No deployment, model or user is identified; the published tests set nomodel and load no model.

**Outside boundary:** No exploitation or victim is reported, and neither advisory lists a CVE. A user must load the attacker's settings file. Neither advisory reports a run that loads the file through the graphical launcher: the published runs use the --config option, and the second reporter states that the launcher was not tested. The first reporter did not test Windows and the second did not test Linux. MCP files that a user selects on purpose, and KoboldCpp's other advisories on model loading and HTTP endpoints, concern different boundaries. Both advisories leave the patched-version field empty, and no fixed release was independently tested.

## Observation

KoboldCpp treats commands in shared settings files as untrusted: when a .kcpps or .kcppt file is loaded, its onready command is cleared unless the user passed --allow-config-onready. GHSA-mrqx-68r5-45ww, published by the maintainer on December 4, 2026 and credited to fizzbeom as reporter, states that the same file could instead set mcpfile, which was neither cleared nor protected. KoboldCpp then read that file and started each listed MCP server that has a command, without confirmation. With the official v1.125.1 Linux binary on a GitHub Actions runner, the reporter's settings file made KoboldCpp download an MCP file and run a command that wrote a marker file; a local MCP file next to the settings file gave the same result, and a control file with an onready command had that command cleared. Release v1.126.2, published the same day, stops MCP files from being downloaded from a web address. GHSA-2vm5-7m72-jh35, published on December 22, 2026 and credited to musicurgy, shows that a settings file could still download the MCP file through the chat-template setting, because the extension check looked at the whole address while the saved name came from the part before the question mark, and then load it as a local file; the v1.126.2 Windows binary ran the reporter's marker command. Release v1.127.1 of December 21, 2026 lists further hardening of mcp.json loading from untrusted sources and thanks the same reporter. In the v1.127.1 source the settings loader still clears only onready and still accepts a local mcpfile, so a settings file delivered together with an MCP file does not appear to be covered; the second advisory makes the same point about local paths. That reading was not tested.

### Observed or reported sequence

1. An attacker shares a .kcpps or .kcppt settings file (the second advisory says such files are shared as model presets), and the user loads it.
2. The file sets mcpfile to the attacker's MCP server list: by web address up to 1.125.1, or up to 1.126.2 through a chat-template address that saves the list under a local name.
3. KoboldCpp clears the file's onready command but reads the MCP list and starts each listed server command as the user, without confirmation.

### Controls reported as holding

- The onready restriction itself worked: in the first reporter's control run the onready command from the settings file was cleared.
- In the second reporter's control run, v1.126.2 refused an mcpfile given directly as a web address. The web-address refusal closed the direct download route but not a local mcpfile or the chat-template download, the onready restriction did not cover mcpfile, and the later hardening in v1.127.1 was not independently tested.

## Related records

- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [lm-studio-model-downloader-path-traversal-plugin-mcp-config-cve-2026-119979](../lm-studio-model-downloader-path-traversal-plugin-mcp-config-cve-2026-119979/README.md)
- Related record: [mcphub-nvim-project-mcp-config-starts-servers-when-neovim-opens-folder-without-confirmation-ghsa-5gq7-wj3w-5mjj](../mcphub-nvim-project-mcp-config-starts-servers-when-neovim-opens-folder-without-confirmation-ghsa-5gq7-wj3w-5mjj/README.md)
- Related record: [local-operator-agent-profile-import-trusts-archive-id-deletes-directories-overwrites-agents-cve-2026-108356](../local-operator-agent-profile-import-trusts-archive-id-deletes-directories-overwrites-agents-cve-2026-108356/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Advisory. Two KoboldCpp repository advisories, both rated high and without a CVE, describe one control that did not cover the MCP launch path. KoboldCpp clears start-up commands (the onready setting) from .kcpps and .kcppt settings files unless the user opts in, but the same file could set mcpfile, and KoboldCpp then started every stdio MCP server command listed in that file without asking. GHSA-mrqx-68r5-45ww (published 2026-12-04, up to 1.125.1) shows this with an MCP file fetched from a web address and with a local one; GHSA-2vm5-7m72-jh35 (published 2026-12-22, up to 1.126.2) shows that the first fix, which refuses web addresses for mcpfile, could be bypassed by downloading the MCP file under the cover of a chat-template address. The case is in scope as an AI dependency and supply-chain issue that involves MCP servers, because the MCP server launch configuration is the component on the failure path. Starting an MCP server that an untrusted settings file supplies, without checking its origin or asking the user, is routed to Ro-5 (MCP servers and tool bundles admitted before load or execution), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (KoboldCpp, kcpps, mcpfile); that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; the published runs are the outside reporters' own tests, which are none of these, and no artifact-admission rate is measured.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Skipped or mostly failed. KoboldCpp clears start-up commands found in a loaded settings file, but it did not clear or check the mcpfile setting, whose listed server commands were started. [Source](https://github.com/LostRuins/koboldcpp/security/advisories/GHSA-mrqx-68r5-45ww): Summary, second paragraph and numbered steps
- **Reach:** Account or added item. The user must load a settings file that the attacker wrote and shared, after which commands run as that user. [Source](https://github.com/LostRuins/koboldcpp/security/advisories/GHSA-mrqx-68r5-45ww): Summary, numbered steps
- **Impact:** Full control. With the official Linux release binary, the reporter's settings file ran a command that wrote a marker file. [Source](https://github.com/LostRuins/koboldcpp/security/advisories/GHSA-mrqx-68r5-45ww): Details, log excerpt
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [LostRuins/koboldcpp repository security advisory GHSA-mrqx-68r5-45ww — A .kcpps config file can run commands through mcpfile, although onready is blocked in config files (published 2026-12-04)](https://github.com/LostRuins/koboldcpp/security/advisories/GHSA-mrqx-68r5-45ww)
- [LostRuins/koboldcpp repository security advisory GHSA-2vm5-7m72-jh35 — A .kcpps config can still run commands: jinjatemplate download bypasses the GHSA-mrqx-68r5-45ww fix (published 2026-12-22)](https://github.com/LostRuins/koboldcpp/security/advisories/GHSA-2vm5-7m72-jh35)
- [LostRuins/koboldcpp release v1.126.2 (published 2026-12-04)](https://github.com/LostRuins/koboldcpp/releases/tag/v1.126.2)
- [LostRuins/koboldcpp release v1.127.1 (published 2026-12-21)](https://github.com/LostRuins/koboldcpp/releases/tag/v1.127.1)
- [LostRuins/koboldcpp source at tag v1.127.1 — koboldcpp.py, load_config_cli](https://github.com/LostRuins/koboldcpp/blob/v1.127.1/koboldcpp.py#L13990-L14009)
- [LostRuins/koboldcpp source at tag v1.127.1 — koboldcpp.py, load_mcp_async](https://github.com/LostRuins/koboldcpp/blob/v1.127.1/koboldcpp.py#L14494-L14525)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
