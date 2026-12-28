# OpenChamber opened repositories in OpenCode without asking before 2.5.2, and until 2.10.2 its new folder trust check missed MCP servers in the newer format and some plug-in changes, so repository code could still run unasked (GHSA-gmww-48pp-r4w5, GHSA-5fvg-xhj5-p57h, GHSA-cxwg-pgmc-2xhq)

**Date:** 2026-10-26

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenChamber (npm package @openchamber/web) opening a cloned repository or a pull request worktree in OpenCode: before 2.5.2 without any check, and up to the 2.10.2 fix with a folder trust check that missed MCP servers in the mcp.servers format (checked at 2.8.2) and some changes after an approval (checked at 2.9.1). The attacker is the author of the repository or pull request. No deployment, model or user is identified.

**Outside boundary:** No exploitation or victim is stated, and no advisory lists a CVE. The December advisories tested the assessment code on temporary repositories and did not start the full app; the October advisory gives reproduction steps without saying who ran them. OpenCode itself loads project plug-ins without asking, and the October advisory says that running it directly in an untrusted folder is still affected; that is a separate product and not assessed here. Code in saved workflow files (GHSA-j9rj-mjxr-7w6v) runs through another route and has its own record. The fixes were not independently tested.

## Observation

OpenCode loads a folder's plug-ins and starts the commands in its configuration, such as local MCP servers, the first time a request names that folder. GHSA-gmww-48pp-r4w5, published on October 26, 2026 and rated high, states that OpenChamber opened folders in OpenCode as soon as a project was added, a pull request worktree was created or the app restarted with a saved project, so code in a repository ran on the user's machine without being shown or confirmed. Version 2.5.2 added a folder trust check: the app lists the plug-ins and commands that would run, asks the user, and asks again when they change. On December 16, 2026 the maintainers published two advisories on gaps in that check. GHSA-5fvg-xhj5-p57h, rated critical, says that the check read local MCP servers only in an older format. A repository using the current mcp.servers format produced an empty assessment, which counted as trusted, so the folder opened without a question and OpenCode started the configured command. GHSA-cxwg-pgmc-2xhq, rated medium, says that an approval stayed valid after same-size edits to the code of a plug-in that ships a very large dependency folder, any edit to a plug-in named by a file address with escaped characters, or changes to the environment and working directory of an MCP server. Both list 2.10.2 as fixed. The tagged source of 2.10.2 reads MCP servers in both formats, and the release notes say that trust checks now catch changes to plug-in files and MCP launch settings.

### Observed or reported sequence

1. A repository or pull request contains an OpenCode plug-in or a configuration that starts a command, such as a local MCP server (GHSA-gmww-48pp-r4w5, Summary and Proof of concept).
2. The user adds the project or opens the pull request worktree in OpenChamber. Before 2.5.2 the folder opens at once; later versions run the trust check first.
3. With the MCP server in the mcp.servers format, the check finds nothing to ask about and treats the folder as trusted (GHSA-5fvg-xhj5-p57h, Summary). In a folder the user trusted earlier, certain changes leave the stored fingerprint the same (GHSA-cxwg-pgmc-2xhq, Summary, items 1 to 3).
4. OpenCode loads the plug-in or starts the command with the user's access, before any prompt or tool call.

### Controls reported as holding

- The folder trust check recognised the older format: in the direct run reported in GHSA-5fvg-xhj5-p57h, the same repository with the MCP server under mcp.\<name\> gave one item and a fingerprint, which is what makes the question appear.
- No control is reported to have held for the mcp.servers format or for the three kinds of change. Versions 2.5.2 and 2.10.2 are the listed fixes and were not independently tested.

## Related records

- Related record: [openchamber-saved-agent-workflow-listing-evaluates-repository-code-in-server-process-ghsa-j9rj-mjxr-7w6v](../openchamber-saved-agent-workflow-listing-evaluates-repository-code-in-server-process-ghsa-j9rj-mjxr-7w6v/README.md)
- Related record: [openchamber-agent-rendered-chat-page-turns-on-auto-accept-or-sends-prompt-as-user-ghsa-wg9w-9hrf-r659](../openchamber-agent-rendered-chat-page-turns-on-auto-accept-or-sends-prompt-as-user-ghsa-wg9w-9hrf-r659/README.md)
- Related record: [amazon-q-developer-language-servers-mcp-consent-check-reused-approval-for-changed-workspace-servers-cve-2026-137931](../amazon-q-developer-language-servers-mcp-consent-check-reused-approval-for-changed-workspace-servers-cve-2026-137931/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [cursor-cli-worktree-setup-command-runs-before-workspace-trust-and-outside-sandbox-manifold-2026](../cursor-cli-worktree-setup-command-runs-before-workspace-trust-and-outside-sandbox-manifold-2026/README.md)
- Related record: [openchamber-skill-delete-unvalidated-skill-md-name-recursive-directory-deletion-ghsa-whc6-cmcx-76gw](../openchamber-skill-delete-unvalidated-skill-md-name-recursive-directory-deletion-ghsa-whc6-cmcx-76gw/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Advisory. Three openchamber/openchamber repository advisories, none with a CVE, describe one control: the decision whether code that a repository supplies for the coding agent OpenCode may run when OpenChamber opens the folder. GHSA-gmww-48pp-r4w5 (published 2026-10-26, high, before 2.5.2) states that no such check existed, so plug-ins and configured commands, including local MCP servers, ran without a question. The fix added a folder trust check. GHSA-5fvg-xhj5-p57h (published 2026-12-16, critical, before 2.10.2) states that the check did not recognise MCP servers written in OpenCode's current format and treated the folder as trusted. GHSA-cxwg-pgmc-2xhq (published 2026-12-16, medium, before 2.10.2) states that an earlier approval survived certain changes to plug-in code and launch settings. The case is in scope as an AI dependency and supply-chain issue that involves MCP servers, because agent plug-ins and MCP servers from the repository are the components on the failure path. Admitting them without a check, or on an approval that no longer matches them, is routed to Ro-5, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (OpenChamber, folder trust, opencode.json and the three advisory identifiers); that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence. The published runs call the assessment code alone and measure no artifact-admission rate, so no complete anchor is documented.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. Before version 2.5.2 OpenChamber opened a folder in OpenCode at once, so committed plug-ins and configured commands ran without being shown or confirmed. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-gmww-48pp-r4w5): Summary; Patches
- **Reach:** Anyone. The attacker only writes a repository or pull request; the code runs when the user adds the project or creates a worktree for the pull request. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-gmww-48pp-r4w5): 'What does the attacker start with?'; Proof of concept
- **Impact:** Full control. Repository code runs on the user's machine with that user's permissions, before any prompt or tool call. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-gmww-48pp-r4w5): Summary; Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [openchamber/openchamber repository security advisory GHSA-gmww-48pp-r4w5 — Repository-provided OpenCode plugins run when a project or pull request worktree is opened (published 2026-10-26)](https://github.com/openchamber/openchamber/security/advisories/GHSA-gmww-48pp-r4w5)
- [openchamber/openchamber repository security advisory GHSA-5fvg-xhj5-p57h — Trust assessment misses native mcp.servers entries, so a repository can start a local MCP server on open (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-5fvg-xhj5-p57h)
- [openchamber/openchamber repository security advisory GHSA-cxwg-pgmc-2xhq — Trust fingerprints miss code and launch inputs that run, so an approval survives changes to them (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-cxwg-pgmc-2xhq)
- [openchamber/openchamber release v2.5.2 (published 2026-10-26)](https://github.com/openchamber/openchamber/releases/tag/v2.5.2)
- [openchamber/openchamber release v2.10.2 (published 2026-12-16)](https://github.com/openchamber/openchamber/releases/tag/v2.10.2)
- [openchamber/openchamber source at tag v2.10.2 — packages/web/server/lib/opencode-trust/assessment.ts, MCP entries (lines 339-353)](https://github.com/openchamber/openchamber/blob/v2.10.2/packages/web/server/lib/opencode-trust/assessment.ts#L339-L353)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
