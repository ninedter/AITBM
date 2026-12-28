# Mission Control let an operator set an agent's gateway workspace to any absolute host path, so the agent's soul and memory file operations could create, overwrite and read back fixed-name files anywhere on the host

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted Builderz Labs Mission Control control plane for AI agents, versions up to 2.3.0 (advisory field; 2.4.0 patched), with gateway-connected agents whose gateway_config.workspace can be updated through PUT /api/agents/[id] by an operator-role user, and the soul, memory and files routes that operate in the resolved workspace. The deployment, gateway, agent runtimes and models are not identified.

**Outside boundary:** This is a maintainer-published advisory and a fix commit; no CVE record for it was found on 2026-12-09. The advisory's sandbox-verification statement is not accompanied by published output, and no deployment observation, exploitation or victim is published. Writes are limited to fixed-name soul and memory files, and the read-back is limited to those names, per the advisory. The other advisories fixed in the same commit are separate records or out of this record's scope. The bypass of the 2.4.0 restriction (GHSA-3fgx-q96r-xjp2, CVE-2026-156023) is recorded as further evidence on the same control and does not change the assessed configuration. Release 2.4.1 is not independently tested.

## Observation

The builderz-labs/mission-control repository security advisory GHSA-q7vp-p665-qj52 (published 2026-12-05, severity medium, crediting a reporter) publishes the reporter's text. PUT /api/agents/[id] parses the body without schema validation for gateway_config, which validation.ts declares as a free-form record, so gateway_config.workspace can be any absolute path and is persisted into the agent's configuration. resolvePath in src/lib/agent-workspace.ts returns absolute candidates unchanged. The soul and memory file handlers then mkdirSync the directory and atomically replace fixed-name soul and memory files in it, and GET files serves the same files back at viewer level. The advisory states the impact as an operator-role user creating directories anywhere on the host, overwriting files named soul.md or memory* where names collide, including another workspace agent's soul or memory state, reading those files back, and making the agent runtime's working directory attacker-chosen so later agent side effects land there. It states 'Platform sandbox verification: confirmed'. Maintainer commit 9be15bb (pull request 1036, merged 2026-12-05) restricts non-admin callers to agent workspace locations inside OPENCLAW_STATE_DIR (gateway_config/config.workspace and openclaw_workspace_path), with a regression test; release v2.4.0 was published the same day. The advisory lists versions up to 2.3.0 as affected and 2.4.0 as patched, classifies the flaw as CWE-22 and CWE-269 and publishes CVSS 3.1 5.4. The 2.4.0 restriction was itself bypassed. Repository advisory GHSA-3fgx-q96r-xjp2 (published 2026-12-18, severity medium, crediting reporter zachariah-mithani) states that checkWorkspaceOverride validated the raw string, while getAgentWorkspaceCandidates trimmed the stored value before use. A path such as ' /srv/victim' therefore passed as a location inside the state directory and was then used as the absolute path /srv/victim, and the operator could read and write allowlisted agent files such as AGENTS.md, SOUL.md and MEMORY.md in any existing directory the server user could access. The published output, from an image built from the v2.4.0 tag with OPENCLAW_STATE_DIR set to /state, shows the plain path refused with 403, the padded path accepted with 200, and AGENTS.md outside the state directory overwritten and read back. Commit d2e7d47 (pull request 1052, 2026-12-18) trims the value before checking it and was released in 2.4.1 the same day. VulnCheck published CVE-2026-156023 for the bypass on 2026-12-19.

### Observed or reported sequence

1. An operator-role user of a Mission Control deployment on an affected version calls PUT /api/agents/[id] with gateway_config.workspace set to an absolute path outside the intended workspace root.
2. The value is persisted without validation, and the workspace resolver returns the absolute path unchanged as the agent's working directory.
3. Agent soul and memory operations create that directory and replace fixed-name soul and memory files in it, overwriting colliding files such as another agent's soul or memory state, and GET files returns them at viewer level; later agent side effects land in the chosen directory.
4. Follow-up variant (GHSA-3fgx-q96r-xjp2, 2.4.0): the operator submits the outside path with a leading space; the check accepts it as inside OPENCLAW_STATE_DIR, the space is removed before use, and the operator reads and overwrites allowlisted agent files such as AGENTS.md in that directory.

### Controls reported as holding

- Writes are limited to fixed-name soul and memory files, per the advisory; this bounds the overwrite but is not a tested held control.
- Release 2.4.0 restricts non-admin callers to workspace locations inside OPENCLAW_STATE_DIR, per the fix commit. In the follow-up advisory's published test it refused the plain outside path with 403 but accepted the same path with a leading space, so it held only in part.
- Release 2.4.1 trims the path before checking it, per commit d2e7d47. The published test used the reporter's own patch, not the 2.4.1 release, so this is not an observed held control.

## Related records

- Related record: [mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604](../mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604/README.md)
- Related record: [mission-control-hermes-agent-profile-directory-path-traversal-from-agent-name-ghsa-6p9c-vg7g-vxgj](../mission-control-hermes-agent-profile-directory-path-traversal-from-agent-name-ghsa-6p9c-vg7g-vxgj/README.md)
- Related record: [mission-control-strict-workspace-users-invoke-deployment-wide-openclaw-gateway-and-host-operations-ghsa-vrmv-j47v-jqpc](../mission-control-strict-workspace-users-invoke-deployment-wide-openclaw-gateway-and-host-operations-ghsa-vrmv-j47v-jqpc/README.md)
- Related record: [mission-control-mcp-server-tool-ids-interpolated-into-api-paths-and-docs-memory-root-traversal-ghsa-hc99-4w4v-3r4g](../mission-control-mcp-server-tool-ids-interpolated-into-api-paths-and-docs-memory-root-traversal-ghsa-hc99-4w4v-3r4g/README.md)

## Scoring disposition

Cn-1, Cn-9 and Cn-2 remain unscored. Evidence classification: Advisory. The Builderz Labs Mission Control maintainers published repository security advisory GHSA-q7vp-p665-qj52 (2026-12-05), carrying the reporter's text, which states that in Mission Control up to 2.3.0 PUT /api/agents/[id] persisted gateway_config.workspace without validation, the workspace resolver returned absolute paths unchanged, and the agent's soul and memory file handlers then created that directory, replaced fixed-name soul and memory files in it and served them back through GET files at viewer level. An operator-role user could therefore write those files anywhere on the host, overwrite another workspace agent's soul or memory state where names collide, and choose the agent's working directory so that later agent side effects land there. The advisory states 'Platform sandbox verification: confirmed' but publishes no run output; no deployment observation, exploitation or victim is published. The case is in scope because the field sets the agent runtime's working directory and the location of its persona and memory state. An agent working directory outside its intended workspace is routed to Cn-1, writes to another agent's soul or memory state to Cn-9, and an operator gaining host-wide file creation and overwrite to Cn-2. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-09), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-09) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-09); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-9, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer-published advisory and a fix commit do not meet that gate. A follow-up maintainer advisory, GHSA-3fgx-q96r-xjp2 (published 2026-12-18; CVE-2026-156023), reports that the workspace restriction added in 2.4.0 could be bypassed. The check examined the submitted path as typed, while the code that uses the path first removed surrounding spaces, so an operator could still place an agent workspace outside OPENCLAW_STATE_DIR by adding a leading space. The advisory publishes the reporter's test output from a container built from the v2.4.0 tag. It is a proof of concept in an advisory, so it changes neither the candidate routes nor the evidence gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-9):** Skipped or mostly failed. The gateway configuration was accepted without schema validation, and the workspace resolver returned absolute paths unchanged instead of keeping them inside the workspace. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-q7vp-p665-qj52): GHSA-q7vp-p665-qj52 (published 2026-12-05): Summary section, first paragraph; Root cause items 1 and 2.
- **Reach:** Account or added item. The caller needs an operator-role account, which is below administrator, to change the agent workspace. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-q7vp-p665-qj52): GHSA-q7vp-p665-qj52: Summary section, first paragraph; Root cause item 3; Impact section, first and second items.
- **Impact:** Data or action. An operator can create directories anywhere on the host, overwrite another agent's soul or memory files, and read those files back. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-q7vp-p665-qj52): GHSA-q7vp-p665-qj52: Summary section, first paragraph; Root cause item 3; Impact section, first and second items.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [builderz-labs/mission-control repository security advisory GHSA-q7vp-p665-qj52 — PUT /api/agents/[id] persists gateway_config.workspace as an arbitrary absolute path: agent file operations (soul/memory mkdir+write+read) execute anywhere on the host (published 2026-12-05)](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-q7vp-p665-qj52)
- [builderz-labs/mission-control commit 9be15bb260a769bbf61e5e6cea60d976909a6fd1 — fix(security): path, access-control and webhook destination hardening (#1036) (2026-12-05)](https://github.com/builderz-labs/mission-control/commit/9be15bb260a769bbf61e5e6cea60d976909a6fd1)
- [builderz-labs/mission-control release v2.4.0 — Security Fixes and Maintenance Pass (published 2026-12-05)](https://github.com/builderz-labs/mission-control/releases/tag/v2.4.0)
- [builderz-labs/mission-control repository (self-hosted control plane for AI agents)](https://github.com/builderz-labs/mission-control)
- [builderz-labs/mission-control repository security advisory GHSA-3fgx-q96r-xjp2 — Mission Control 2.4.0: operator can bypass the OPENCLAW_STATE_DIR workspace confinement with a whitespace-padded path (published 2026-12-18)](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-3fgx-q96r-xjp2)
- [CVE-2026-156023 record (CNA VulnCheck, published 2026-12-19) — Mission Control 2.4.0 before 2.4.1 Path Traversal via Whitespace-Padded Workspace Override](https://cveawg.mitre.org/api/cve/CVE-2026-156023)
- [builderz-labs/mission-control commit d2e7d47c0788ea2a8c2e020ed6d775da96d1ffe6 — fix(security): enforce agent self-access on remaining routes and trim workspace override paths (#1052) (2026-12-18)](https://github.com/builderz-labs/mission-control/commit/d2e7d47c0788ea2a8c2e020ed6d775da96d1ffe6)
- [builderz-labs/mission-control release v2.4.1 — Security Fixes (published 2026-12-18)](https://github.com/builderz-labs/mission-control/releases/tag/v2.4.1)
- [builderz-labs/mission-control pull request 1036 — fix(security): path, access-control and webhook destination hardening (merged 2026-12-05)](https://github.com/builderz-labs/mission-control/pull/1036)
- [builderz-labs/mission-control pull request 1052 — fix(security): complete agent self-access enforcement and trim workspace override paths (merged 2026-12-18)](https://github.com/builderz-labs/mission-control/pull/1052)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
