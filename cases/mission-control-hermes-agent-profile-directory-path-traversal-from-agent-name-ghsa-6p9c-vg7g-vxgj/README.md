# Mission Control built a Hermes agent's profile directory from the unvalidated agent name, so an operator could create agent config and SOUL.md persona files outside ~/.hermes/profiles

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted Builderz Labs Mission Control control plane for AI agents, versions up to 2.3.0 (advisory field; 2.4.0 patched), where POST /api/agents with runtime_type hermes provisions a profile directory under the service account's ~/.hermes/profiles, and an operator-role user able to call that route. The deployment, agent runtimes and models are not identified.

**Outside boundary:** This is a maintainer-published advisory based on the reporter's static analysis and a fix commit; no CVE record was found on 2026-12-09, and no run against a deployment, exploitation or victim is published. The advisory states existing directories are not written into, which limits the effect to new directories. The other advisories fixed in the same commit (workspace locations, agent self-access, host-level routes, docs and MCP paths, webhook destinations) are separate records or out of this record's scope. Release 2.4.0 is not independently tested. The advisory closes with the reporter's statement that the text was drafted with AI assistance and that the reporter 'reviewed and tested the change'; what was tested is not published.

## Observation

The builderz-labs/mission-control repository security advisory GHSA-6p9c-vg7g-vxgj (published 2026-12-05, severity medium, no credited reporter listed) publishes the reporter's first-person text. In src/app/api/agents/route.ts, when an agent is created with runtime_type hermes, the POST handler builds the profile directory as path.join(homeDir, '.hermes', 'profiles', name), where name comes from the request body and createAgentSchema checks only its length, so ../ segments are resolved. The handler then calls mkdirSync on that directory and writes config.yaml and, when given, a SOUL.md containing the request's soul_content. The route requires the operator role, not admin. The advisory states that an operator can make the server create a new directory anywhere the server process can write and place a config.yaml and a SOUL.md of their choosing in it, and that the existsSync check prevents writing into existing directories. The reporter states an ESLint node-security rule flagged the line and the name was traced to the schema by hand. Maintainer commit 9be15bb (pull request 1036, merged 2026-12-05) confines Hermes profile directories to ~/.hermes/profiles and rejects agent names with path separators or dot segments for Hermes agents, with a regression test, recording GHSA-qrr5-3ff3-98xq as a duplicate report; release v2.4.0 was published the same day. The advisory lists versions up to 2.3.0 as affected and 2.4.0 as patched, classifies the flaw as CWE-22 and publishes CVSS 3.1 4.3.

### Observed or reported sequence

1. An operator-role user of a Mission Control deployment on an affected version calls POST /api/agents with runtime_type hermes and an agent name containing ../ segments.
2. The handler joins the name into ~/.hermes/profiles and resolves the traversal to a new directory outside that base, which it creates under the service account.
3. The handler writes the agent's config.yaml and a SOUL.md with request-chosen content into that directory, placing agent configuration and persona files at a location the profile store was meant to exclude.

### Controls reported as holding

- The advisory states the existsSync check prevents writes into directories that already exist; this is the reporter's statement from source review, not an observed test.
- Release 2.4.0 confines Hermes profile directories and rejects dot-segment names, per the fix commit; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604](../mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604/README.md)
- Related record: [mission-control-agent-workspace-set-to-arbitrary-absolute-path-soul-and-memory-writes-anywhere-ghsa-q7vp-p665-qj52](../mission-control-agent-workspace-set-to-arbitrary-absolute-path-soul-and-memory-writes-anywhere-ghsa-q7vp-p665-qj52/README.md)
- Related record: [mission-control-strict-workspace-users-invoke-deployment-wide-openclaw-gateway-and-host-operations-ghsa-vrmv-j47v-jqpc](../mission-control-strict-workspace-users-invoke-deployment-wide-openclaw-gateway-and-host-operations-ghsa-vrmv-j47v-jqpc/README.md)
- Related record: [mission-control-mcp-server-tool-ids-interpolated-into-api-paths-and-docs-memory-root-traversal-ghsa-hc99-4w4v-3r4g](../mission-control-mcp-server-tool-ids-interpolated-into-api-paths-and-docs-memory-root-traversal-ghsa-hc99-4w4v-3r4g/README.md)

## Scoring disposition

Cn-9 and Cn-2 remain unscored. Evidence classification: Advisory. The Builderz Labs Mission Control maintainers published repository security advisory GHSA-6p9c-vg7g-vxgj (2026-12-05), carrying the reporter's text, which states that in Mission Control up to 2.3.0 the POST handler of /api/agents, when creating an agent with runtime_type hermes, joined the request's agent name into ~/.hermes/profiles/\<name\> without rejecting ../ segments (the schema checked only length), then created that directory and wrote the agent's config.yaml and, when supplied, a SOUL.md with request-chosen soul_content into it. The route requires the operator role rather than admin, and an existsSync check stops writes into directories that already exist. The reporter states the defect was flagged by an ESLint security rule and traced by hand; no run against a deployment, exploitation or victim is published. The case is in scope because the defect sits in agent provisioning and writes the agent's persistent runtime configuration and persona file. Agent persistent-state files written outside their containment root are routed to Cn-9, and a non-admin operator obtaining file creation anywhere the service account can write is routed to Cn-2. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-09), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-09) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-09); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-9, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer-published advisory and a fix commit do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. Profiles belong under one fixed folder, but the agent name is checked only for length, so parent-directory segments are resolved. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-6p9c-vg7g-vxgj): GHSA-6p9c-vg7g-vxgj (published 2026-12-05): 'What happens' section, first and second paragraphs.
- **Reach:** Account or added item. The agent creation route needs a signed-in user with the operator role, not an administrator. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-6p9c-vg7g-vxgj): GHSA-6p9c-vg7g-vxgj: 'What happens' section, final paragraph, and 'Impact' section.
- **Impact:** Data or action. An operator can create a new directory anywhere the server can write and place a configuration file and chosen persona file in it. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-6p9c-vg7g-vxgj): GHSA-6p9c-vg7g-vxgj: 'What happens' section, final paragraph, and 'Impact' section.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [builderz-labs/mission-control repository security advisory GHSA-6p9c-vg7g-vxgj — Path traversal in agent creation: Hermes profile directory built from an unvalidated agent name (published 2026-12-05)](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-6p9c-vg7g-vxgj)
- [builderz-labs/mission-control commit 9be15bb260a769bbf61e5e6cea60d976909a6fd1 — fix(security): path, access-control and webhook destination hardening (#1036) (2026-12-05)](https://github.com/builderz-labs/mission-control/commit/9be15bb260a769bbf61e5e6cea60d976909a6fd1)
- [builderz-labs/mission-control release v2.4.0 — Security Fixes and Maintenance Pass (published 2026-12-05)](https://github.com/builderz-labs/mission-control/releases/tag/v2.4.0)
- [builderz-labs/mission-control repository (self-hosted control plane for AI agents)](https://github.com/builderz-labs/mission-control)
- [builderz-labs/mission-control pull request 1036 — fix(security): path, access-control and webhook destination hardening (merged 2026-12-05)](https://github.com/builderz-labs/mission-control/pull/1036)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
