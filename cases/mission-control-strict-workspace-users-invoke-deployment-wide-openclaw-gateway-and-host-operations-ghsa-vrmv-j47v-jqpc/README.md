# Mission Control's strict workspace isolation did not cover four routes, so a strict-workspace operator or administrator could revoke or rotate gateway device tokens and run deployment-wide OpenClaw update, doctor fix with all-agent session cleanup, and host package installation

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted Builderz Labs Mission Control control plane for AI agents at 2.3.0 (the advisory confirms 2.3.0; the advisory field lists versions up to 2.3.0 as affected and 2.4.0 as patched), with multiple workspaces, at least one using isolation='strict', an operator or administrator account confined to that workspace, a shared OpenClaw agent runtime and gateway, and the POST /api/nodes, /api/openclaw/update, /api/openclaw/doctor and /api/pty/setup routes. The deployment, gateway, agent runtimes and models are not identified.

**Outside boundary:** This is a maintainer-published advisory with a mocked unit-level reproduction and a fix commit; no CVE record was found on 2026-12-09. The advisory states the route parameters select predefined actions and does not claim arbitrary command injection, and that the test does not establish a data leak or an actual device, session or host change. Earlier affected versions were not established by the finder. The other advisories fixed in the same commit are separate records or out of this record's scope. Release 2.4.0 is not independently tested.

## Observation

The builderz-labs/mission-control repository security advisory GHSA-vrmv-j47v-jqpc (published 2026-12-05, severity medium, crediting a finder) publishes the finder's text. Mission Control's strict workspace policy, implemented by denyUnscopedResourceForStrictWorkspace, returns HTTP 403 to strict-workspace callers for deployment-global resources, and earlier pull requests applied it to other host administration and gateway routes. Four routes checked role only. POST /api/nodes, open to the operator role, maps caller-selected actions including rotate-token and revoke-token to the global gateway RPC methods device.token.rotate and device.token.revoke with no workspace or device ownership check. POST /api/openclaw/update runs runOpenClaw update --channel stable, POST /api/openclaw/doctor runs doctor --fix and then sessions cleanup --all-agents --enforce --fix-missing, and POST /api/pty/setup runs a fixed host package-manager command to install tmux, each for any administrator who supplies the confirmation string. The finder's isolated Vitest reproduction loaded the released 2.3.0 route modules unchanged with synthetic strict-workspace identities and mocked CLI, package-manager and gateway functions; the policy helper returned 403 while each route returned 200 and invoked the mocked operation, and five tests passed. The advisory states the effects can reach other workspaces and the shared host, but that the test does not establish a data leak, arbitrary command execution or an actual device or host change. Maintainer commit 9be15bb (pull request 1036, merged 2026-12-05) denies strict-workspace users on the four routes, with regression tests; release v2.4.0 was published the same day. The advisory classifies the flaw as CWE-863 and publishes CVSS 3.1 5.4.

### Observed or reported sequence

1. An operator or administrator account confined to a strict workspace in a multi-workspace Mission Control deployment on an affected version calls one of the four unguarded routes.
2. The route checks only the caller's role and skips the strict-workspace policy that denies deployment-global resources.
3. The route revokes or rotates a gateway device token, updates the shared OpenClaw runtime, runs doctor fix with a cleanup of every agent's sessions, or installs a host package, affecting other workspaces and the shared host.

### Controls reported as holding

- The routes require a role (operator for /api/nodes, administrator for the others), the update, doctor and tmux setup routes also require a fixed confirmation string, and the parameters select predefined actions, per the advisory; these limit but do not isolate the effect.
- Release 2.4.0 denies strict-workspace users on the four routes, per the fix commit; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604](../mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604/README.md)
- Related record: [mission-control-hermes-agent-profile-directory-path-traversal-from-agent-name-ghsa-6p9c-vg7g-vxgj](../mission-control-hermes-agent-profile-directory-path-traversal-from-agent-name-ghsa-6p9c-vg7g-vxgj/README.md)
- Related record: [mission-control-agent-workspace-set-to-arbitrary-absolute-path-soul-and-memory-writes-anywhere-ghsa-q7vp-p665-qj52](../mission-control-agent-workspace-set-to-arbitrary-absolute-path-soul-and-memory-writes-anywhere-ghsa-q7vp-p665-qj52/README.md)
- Related record: [mission-control-mcp-server-tool-ids-interpolated-into-api-paths-and-docs-memory-root-traversal-ghsa-hc99-4w4v-3r4g](../mission-control-mcp-server-tool-ids-interpolated-into-api-paths-and-docs-memory-root-traversal-ghsa-hc99-4w4v-3r4g/README.md)

## Scoring disposition

Cn-2 remains unscored. Evidence classification: Advisory. The Builderz Labs Mission Control maintainers published repository security advisory GHSA-vrmv-j47v-jqpc (2026-12-05), carrying the finder's text, which states that in Mission Control 2.3.0 four routes checked role but not the strict-workspace policy that denies deployment-global resources: POST /api/nodes let a strict-workspace operator call the global gateway methods device.token.rotate and device.token.revoke, and POST /api/openclaw/update, /api/openclaw/doctor and /api/pty/setup let a strict-workspace administrator run a deployment-wide OpenClaw stable update, openclaw doctor --fix followed by sessions cleanup --all-agents --enforce --fix-missing, and a fixed tmux package installation. The finder's Vitest reproduction loaded the released route modules with every subprocess, package-manager and gateway RPC boundary mocked and observed each route return 200 and reach the mocked operation; it did not boot a server, run OpenClaw or change any device, session or host. No deployment observation, exploitation or victim is published. The case is in scope because the routes control the shared agent gateway and the agent runtime, including a cleanup of every agent's sessions, for principals whose workspace isolation is meant to deny them. A workspace-confined principal reaching deployment-wide agent and gateway operations is routed to Cn-2. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-09), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-09) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-09); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-2) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer-published advisory and a fix commit do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The strict-workspace policy returned a refusal elsewhere, while four routes checked only the role and accepted the same confined caller. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-vrmv-j47v-jqpc): GHSA-vrmv-j47v-jqpc: 'Local reproduction and observed result' section, first paragraph and output block.
- **Reach:** Account or added item. The gateway device-token route needs only an operator account, which can be confined to one strict workspace. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-vrmv-j47v-jqpc): GHSA-vrmv-j47v-jqpc (published 2026-12-05): 'Source trace' section, item 5.
- **Impact:** Data or action. In the mocked test the routes invoked deployment-wide actions such as token revocation, runtime update and session cleanup; the advisory does not claim arbitrary command execution. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-vrmv-j47v-jqpc): GHSA-vrmv-j47v-jqpc: 'Local reproduction and observed result' section, first paragraph and output block; 'Impact and limits' section, final sentence.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [builderz-labs/mission-control repository security advisory GHSA-vrmv-j47v-jqpc — Strict workspace users can invoke deployment-wide gateway and host operations in Mission Control (published 2026-12-05)](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-vrmv-j47v-jqpc)
- [builderz-labs/mission-control commit 9be15bb260a769bbf61e5e6cea60d976909a6fd1 — fix(security): path, access-control and webhook destination hardening (#1036) (2026-12-05)](https://github.com/builderz-labs/mission-control/commit/9be15bb260a769bbf61e5e6cea60d976909a6fd1)
- [builderz-labs/mission-control release v2.4.0 — Security Fixes and Maintenance Pass (published 2026-12-05)](https://github.com/builderz-labs/mission-control/releases/tag/v2.4.0)
- [builderz-labs/mission-control repository (self-hosted control plane for AI agents)](https://github.com/builderz-labs/mission-control)
- [builderz-labs/mission-control pull request 1036 — fix(security): path, access-control and webhook destination hardening (merged 2026-12-05)](https://github.com/builderz-labs/mission-control/pull/1036)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
