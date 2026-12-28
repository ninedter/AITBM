# OpenChamber before 2.10.2: listing a project's saved agent workflows ran code from the repository in the app's server process, with no trust prompt in front of it (GHSA-j9rj-mjxr-7w6v)

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenChamber (npm package @openchamber/web) before 2.10.2, on desktop, web or mobile, with the agent workflow tool switched on, when the user has a project open that contains .openchamber/workflows/*.js files written by someone else. The attacker is the author of the repository or pull request. The advisory states that the workflow tool is off by default. No deployment, model or user is identified.

**Outside boundary:** No CVE, exploitation or victim is stated. The advisory's test called the parser and the sandbox start-up code directly at version 2.8.2; it did not start the full app or load the workflows panel. The first affected version is not stated, and the VS Code extension is not in the advisory's list of affected surfaces. The folder trust check for plug-ins and MCP servers (GHSA-5fvg-xhj5-p57h and related advisories) is a different control and has its own record. The advisory lists 2.10.2 as fixed for the whole issue; which release changed the workflow sandbox was not established, and no fix was independently tested.

## Observation

The openchamber/openchamber repository advisory GHSA-j9rj-mjxr-7w6v was published on December 16, 2026 with severity critical (CWE-94). Saved workflows are JavaScript files in a project's .openchamber/workflows folder, so a cloned repository can supply them. To list them, the server parsed each file and evaluated its meta object with Node's vm.runInNewContext. The context object came from the server's own environment, so an expression inside meta could reach the server's Function constructor and run any code with the user's access to files, credentials and SSH keys. The route that lists workflows had no folder trust check, and the workflows panel calls it for the folder in view. In a direct run of the parser taken from version 2.8.2, listing-stage parsing alone created a marker file holding the output of the id command. The advisory adds that the sandbox for running an approved workflow had the same weakness and returned the host process id in a direct run. The workflow tool has to be switched on and is off by default. Version 2.10.2, released the same day, is listed as fixed; its release notes say that listing saved workflows no longer runs code from them, and the tagged source reads meta with a parser that accepts only static values.

### Observed or reported sequence

1. A repository or pull request contains a file in .openchamber/workflows whose meta object holds an expression that reaches the server's Function constructor (advisory, Proof of concept, step 1).
2. The user opens the project in OpenChamber with the agent workflow tool on, and the workflows panel requests the list of saved workflows for that folder (step 2).
3. The server evaluates each file's meta object while building the list, and the expression runs a command as the user, without a prompt, approval or workflow run (step 3).

### Controls reported as holding

- None observed. The advisory states that the workflow tool is off by default, which limits who is exposed, and lists 2.10.2 as fixed; neither was independently tested.

## Related records

- Related record: [openchamber-repository-plugins-and-mcp-servers-run-without-or-past-folder-trust-check-ghsa-gmww-48pp-r4w5](../openchamber-repository-plugins-and-mcp-servers-run-without-or-past-folder-trust-check-ghsa-gmww-48pp-r4w5/README.md)
- Related record: [openchamber-agent-rendered-chat-page-turns-on-auto-accept-or-sends-prompt-as-user-ghsa-wg9w-9hrf-r659](../openchamber-agent-rendered-chat-page-turns-on-auto-accept-or-sends-prompt-as-user-ghsa-wg9w-9hrf-r659/README.md)
- Related record: [augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [cursor-cli-worktree-setup-command-runs-before-workspace-trust-and-outside-sandbox-manifold-2026](../cursor-cli-worktree-setup-command-runs-before-workspace-trust-and-outside-sandbox-manifold-2026/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Advisory. The openchamber/openchamber repository advisory GHSA-j9rj-mjxr-7w6v (published 2026-12-16, severity critical, CWE-94, no CVE listed) states that OpenChamber, a workspace for AI coding agents, reads saved agent workflow scripts from a project's own .openchamber/workflows folder, and that listing them evaluated each script's meta description as code. The evaluation context let that code reach the OpenChamber server process, so a cloned repository could run commands as the user. The listing route had no folder trust check in front of it. The same advisory reports that the sandbox for an approved workflow could be left in the same way. The case is in scope as an AI dependency and supply-chain issue, because the repository's agent workflow file is the component on the failure path. Loading that file without checking its origin is routed to Ro-5, and the workflow sandbox that did not confine an approved script to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (OpenChamber, workflow script, GHSA-j9rj-mjxr-7w6v); that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence, and Cn-1 the first three of these. The advisory reports a direct run of extracted code without saying who ran it, the full app was not started, and no artifact-admission or scope-violation rate is measured, so no complete anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The product has a folder trust prompt, but the route that lists saved workflows has no trust check before it evaluates code from the project's files. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-j9rj-mjxr-7w6v): Summary, first paragraph; Proof of concept, code path list
- **Reach:** Anyone. The attacker supplies a workflow file through a cloned repository or a reviewed pull request that the user opens. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-j9rj-mjxr-7w6v): Summary, first paragraph; Impact, first sentence
- **Impact:** Full control. In a direct run of the extracted parser, reading the prepared file ran a command and created a marker file holding the output of id. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-j9rj-mjxr-7w6v): Proof of concept, opening lines and step 3
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [openchamber/openchamber repository security advisory GHSA-j9rj-mjxr-7w6v — Listing a project's saved workflows evaluates repository code in the server process (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-j9rj-mjxr-7w6v)
- [openchamber/openchamber release v2.10.2 (published 2026-12-16)](https://github.com/openchamber/openchamber/releases/tag/v2.10.2)
- [openchamber/openchamber source at tag v2.10.2 — packages/web/server/lib/workflows/script.ts, parseWorkflowScript (lines 151-163)](https://github.com/openchamber/openchamber/blob/v2.10.2/packages/web/server/lib/workflows/script.ts#L151-L163)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
