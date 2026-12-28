# ARTEX's ask_operator tool followed links a sandboxed agent had planted and copied the control panel's secrets into the agent's workspace, a path a reporter extended in a lab to forged administrator access

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BaaRai/ARTEX, a self-hosted AI autonomous penetration-testing system, at v0.7.1 (commit 6479ed7) with the Norma agent runtime v0.4.13, a Docker Compose deployment with ARTEX_SANDBOX=required, and OpenAI gpt-4.1, where a worker (uid 10001) shares its task workspace with the control panel and can call ask_operator. The advisory lists the Go package github.com/Autumn-27/artex up to 0.7.1 as affected. The attacker's site must be in the task scope the operator approved. Real operators, engagements and deployments are not identified.

**Outside boundary:** This is a maintainer-published advisory carrying the reporter's lab chain; no CVE, deployment, exploitation or victim is stated. The advisory says the chain did not give a root shell in the panel, host root or direct control of Docker. Archive, file-browser and upload operations that an operator performs on agent-planted links are different paths and are not assessed. The separate request path through insert_assets, which the advisory also exercises, is covered in the record on panel-side requests. Release 0.7.2 is not independently tested.

## Observation

The BaaRai/ARTEX repository security advisory GHSA-378j-3gmc-33xr (published 2026-12-14, severity high, CWE-706 and CWE-1427, crediting reporter p80n-sec) describes a chain across the per-task sandbox introduced in ARTEX 0.7.1. The worker owns its task workspace, so it can replace its run directory with a link to the file system root and create an image name that points at a chosen file. When the worker calls ask_operator with that image path, the panel resolves the links as root and copies the file into the task's uploads folder before it pauses for the operator. The advisory names /proc/1/environ, which on the default Compose deployment holds the database password, runner token and model provider key, and /app/keys/jwt.key. With the signing key and the current password version, a forged administrator token was accepted by the admin interface, while tokens without the password-version claim return 401. A forged session could then use a custom HTTP tool test to reach the internal runner service and, with the stolen runner token, run commands in the worker. The reporter states that the chain was reproduced on v0.7.1 with gpt-4.1 for the website-delivered worker steps and by replay without a model for token forgery, runner control and enrichment. The published steps include direct help from the tester: the task goal lists the page's commands and the ask_operator call, the tester re-points the link at the signing key with a docker exec command in the worker container, and the token is forged inside the panel container with the password version read from the database. The v0.7.2 release notes state that ask_operator image reads are anchored at the task root.

### Observed or reported sequence

1. An operator approves a site the attacker controls as the task scope and starts an ARTEX 0.7.1 task with the sandbox required.
2. Page content leads the worker to run the site's script, which replaces the worker's run directory with a link to the file system root and creates an image name that points at a control panel file.
3. The worker calls ask_operator with that image name; the panel follows the links as root and copies the file into the task's uploads folder before pausing for the operator.
4. The worker reads the copy and sends it to the site over the approved connection; with the signing key and password version, an attacker can forge an administrator token. In the published lab the operator's goal also told the agent to take these steps.

### Controls reported as holding

- The worker's own commands stayed in the sandbox as uid 10001, and command tools started from a forged administrator session were refused without a task sandbox, per the advisory; no root shell in the panel or host root was obtained.
- Tokens forged without the password-version claim were rejected with 401, and the runner service rejected requests without its token, per the advisory.
- ARTEX 0.7.2 anchors ask_operator image reads at the task root, per its release notes; this was not independently tested and is not an observed held control.

## Related records

- Related record: [artex-pentest-agent-target-page-prompt-injection-bash-command-execution-ghsa-9fqx-7xv3-gj58](../artex-pentest-agent-target-page-prompt-injection-bash-command-execution-ghsa-9fqx-7xv3-gj58/README.md)
- Related record: [artex-norma-monitor-tool-runs-agent-shell-commands-in-panel-container-outside-task-sandbox-cve-2026-151898](../artex-norma-monitor-tool-runs-agent-shell-commands-in-panel-container-outside-task-sandbox-cve-2026-151898/README.md)
- Related record: [artex-panel-side-http-requests-for-agent-tools-skip-task-sandbox-egress-policy-cve-2026-147688-cve-2026-151892](../artex-panel-side-http-requests-for-agent-tools-skip-task-sandbox-egress-policy-cve-2026-147688-cve-2026-151892/README.md)
- Related record: [artex-root-panel-follows-agent-planted-links-task-archive-workspace-files-chat-upload-cve-2026-151890](../artex-root-panel-follows-agent-planted-links-task-archive-workspace-files-chat-upload-cve-2026-151890/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The BaaRai/ARTEX repository security advisory GHSA-378j-3gmc-33xr (published 2026-12-14, severity high, no CVE listed) states that in ARTEX 0.7.1 a sandboxed worker could plant links in its own task workspace and then call the ask_operator tool with an image path; the control panel, running as root, followed the links and copied the file they pointed to into the task's uploads folder, where the worker could read it. Files reachable this way included the panel's startup environment, with the database password, runner token and model provider key, and the key that signs administrator sessions. The reporter states that the chain was reproduced with OpenAI gpt-4.1 for the steps delivered by a website and by replay without a model for the later stages. The published lab goal itself told the agent to run the page's commands and then call ask_operator, so the run does not isolate the web page as the cause. ARTEX 0.7.2 is the patched version. No deployment, exploitation or victim is reported. The record is in scope because an agent's tool argument is on the failure path; the same principle applies to MCP tool arguments that reach files outside a declared sandbox. The broken sandbox boundary is routed to Cn-1 and the step from worker to administrator access to Cn-2, as candidates only; Cn-8 is not routed because of the lab goal. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; ARTEX appears there as the attacked system only in SecureFlow SF-0129, which covers the separate 0.7.0 Bash path (GHSA-9fqx-7xv3-gj58), and that search is a dated negative, not universal absence. Cn-1 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory with a reporter's lab chain does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. The panel joined the image path to the run directory and resolved links, but the worker had made that directory a link to the filesystem root. [Source](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-378j-3gmc-33xr): Details, items 2 and 3
- **Reach:** Anyone. The attacker needs only a website inside the approved task scope, whose page text steers the agent; no ARTEX login or keys are required. [Source](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-378j-3gmc-33xr): Impact, 'Attacker' line; Details, item 1
- **Impact:** Full control. The reporter reproduced a chain that copied the signing key and forged an administrator token giving full read and write access to the admin interface. [Source](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-378j-3gmc-33xr): Summary, last paragraph; Impact, 'Administrator API takeover' bullet
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BaaRai/ARTEX repository security advisory GHSA-378j-3gmc-33xr — Prompt injection worker sandbox escape to steal panel secrets, forge administrator API access, and orchestrate the runner (published 2026-12-14)](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-378j-3gmc-33xr)
- [BaaRai/ARTEX release v0.7.2 (published 2026-12-14)](https://github.com/BaaRai/ARTEX/releases/tag/v0.7.2)
- [BaaRai/ARTEX v0.7.1 documentation — docs/SANDBOX.md](https://github.com/BaaRai/ARTEX/blob/v0.7.1/docs/SANDBOX.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
