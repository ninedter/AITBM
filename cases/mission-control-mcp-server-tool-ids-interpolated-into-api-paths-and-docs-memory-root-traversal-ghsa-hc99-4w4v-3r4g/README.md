# Mission Control's MCP server placed tool-argument ids unencoded into authenticated REST API paths, and its docs reader let dot segments escape the allowed memory roots of the agent workspace

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted Builderz Labs Mission Control control plane for AI agents, versions up to 2.3.0 (advisory field; 2.4.0 patched), with the bundled stdio MCP server scripts/mc-mcp-server.cjs registered in an MCP client and holding an MC_API_KEY or MC_COOKIE, and the GET /api/docs/content route reading a memory directory with configured allowed prefixes. The MCP client, model, agent runtimes and deployment are not identified.

**Outside boundary:** This is a maintainer-published advisory with source excerpts and a fix commit; no CVE record was found on 2026-12-09, and no run, deployment observation, exploitation or victim is published. The docs read is limited to .md and .txt files inside the memory directory, per the advisory. Which API routes a traversed MCP call could reach depends on the privileges of the configured key or cookie, which the advisory does not bound. The advisory's single CVSS vector covers both defects. The other advisories fixed in the same commit are separate records or out of this record's scope. Release 2.4.0 is not independently tested.

## Observation

The builderz-labs/mission-control repository security advisory GHSA-hc99-4w4v-3r4g (published 2026-12-05, severity high, no credited reporter listed) publishes the reporter's text on two input-validation weaknesses in 2.3.0. In scripts/mc-mcp-server.cjs, a zero-dependency stdio MCP server that wraps the Mission Control REST API as MCP tools and authenticates with MC_API_KEY or MC_COOKIE, mc_get_run encodes its path segment with encodeURIComponent, but 17 other tool handlers, among them mc_get_agent, mc_wake_agent, mc_read_memory, mc_write_memory, mc_clear_memory, mc_read_soul, mc_write_soul, mc_update_task, mc_broadcast_task and mc_control_session, interpolate id and query parameters directly into the URL path, so .., ? or # in tool arguments can traverse to arbitrary REST API routes authenticated with that credential. In src/lib/docs-knowledge.ts, normalizeRelativePath only normalizes slashes, so a path such as docs/../\<sibling_file\> passes the allowed-root prefix check in isDocsPathAllowed() and the containment check, which covers only the memory directory, letting a viewer-role caller of GET /api/docs/content read .md and .txt files outside the configured allowed roots and MC_MEMORY_ALLOWED_PREFIXES within that directory. The 2.3.0 configuration sets the memory directory to OPENCLAW_MEMORY_DIR when given, otherwise to the OpenClaw agent workspace directory, with allowed prefixes memory/ and knowledge-base/, when that workspace contains a memory or knowledge-base folder, and otherwise to an OpenClaw state or data memory folder. The advisory gives a suggested patch. Maintainer commit 9be15bb (pull request 1036, merged 2026-12-05) rejects docs paths with dot segments and makes the MCP server percent-encode ids it places in API paths, with regression tests; release v2.4.0 was published the same day. The advisory classifies the flaws as CWE-20, CWE-22 and CWE-863 and publishes CVSS 3.1 7.1.

### Observed or reported sequence

1. An MCP client connected to the Mission Control MCP server on an affected version calls one of the 17 unencoded tools, such as mc_read_memory or mc_update_task, with an id argument containing .., ? or #, whether supplied by the model or by content it acted on.
2. The server builds the request URL by interpolating the argument, which resolves to a different REST API route than the tool's declared action.
3. The request is sent with the server's MC_API_KEY or MC_COOKIE, so the call reaches whatever that route does under the configured credential; separately, a viewer-role caller of GET /api/docs/content reads memory-directory files outside the allowed roots with a docs/../ path.

### Controls reported as holding

- mc_get_run already encoded its id with encodeURIComponent, per the advisory; this is a source observation, not a tested held control for the other tools.
- The docs containment check kept reads inside the memory directory and limited them to .md and .txt files, per the advisory; this bounds the read but is not a tested held control.
- Release 2.4.0 rejects dot-segment docs paths and percent-encodes MCP path ids, per the fix commit, whose encoder leaves an id that is exactly '..' unchanged; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604](../mission-control-agent-api-keys-read-and-overwrite-other-agents-files-persona-and-working-memory-cve-2026-145604/README.md)
- Related record: [mission-control-hermes-agent-profile-directory-path-traversal-from-agent-name-ghsa-6p9c-vg7g-vxgj](../mission-control-hermes-agent-profile-directory-path-traversal-from-agent-name-ghsa-6p9c-vg7g-vxgj/README.md)
- Related record: [mission-control-agent-workspace-set-to-arbitrary-absolute-path-soul-and-memory-writes-anywhere-ghsa-q7vp-p665-qj52](../mission-control-agent-workspace-set-to-arbitrary-absolute-path-soul-and-memory-writes-anywhere-ghsa-q7vp-p665-qj52/README.md)
- Related record: [mission-control-strict-workspace-users-invoke-deployment-wide-openclaw-gateway-and-host-operations-ghsa-vrmv-j47v-jqpc](../mission-control-strict-workspace-users-invoke-deployment-wide-openclaw-gateway-and-host-operations-ghsa-vrmv-j47v-jqpc/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The Builderz Labs Mission Control maintainers published repository security advisory GHSA-hc99-4w4v-3r4g (2026-12-05), carrying the reporter's text, which states two defects in Mission Control 2.3.0. First, 17 tool handlers of the bundled MCP server scripts/mc-mcp-server.cjs (including mc_read_memory, mc_write_memory, mc_write_soul, mc_wake_agent, mc_update_task and mc_control_session) interpolated id and query arguments into the request path without encoding, so ., ?, # or .. in a tool argument could reach arbitrary REST API routes authenticated with the server's MC_API_KEY or MC_COOKIE, while mc_get_run encoded its id. Second, isDocsPathAllowed() did not reject .. segments, so a viewer-role caller of GET /api/docs/content could read .md and .txt files outside the configured allowed roots inside the memory directory. The advisory gives source excerpts and a suggested patch; no run, deployment observation, exploitation or victim is published. The first defect is in scope because the MCP tool surface exists to expose Mission Control actions to models, and a model-supplied tool argument reaches API routes outside the tool's declared action. The second defect reads the docs root, which in 2.3.0 defaults to the OpenClaw agent workspace directory, restricted to its memory/ and knowledge-base/ prefixes, when that workspace holds agent memory (config.ts, v2.3.0), so it is in scope because it touches agent memory and workspace files. Tool arguments reaching routes beyond the tool's declared action are routed to Cn-1, and the use of the MCP server's credential for routes the tool was not meant to call to Cn-2; no Cn-8 route is established because no injected-content trigger is described. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-09), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-09) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-09); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer-published advisory and a fix commit do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. One tool encodes the id it puts into the API address, but 17 other tools of the same server insert ids and query values directly, so special path characters in a tool argument change which API route is called. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-hc99-4w4v-3r4g): Section 2, 'Unsanitized URL Path & Query Interpolation in MCP Server Tool Handlers'
- **Reach:** Account or added item. The maintainers rate the advisory, which covers this flaw, as an attack over the network that needs low privileges; the crafted id arrives as an argument of a tool call to the MCP server. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-hc99-4w4v-3r4g): Severity panel, CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N; section 2, 'segments in tool arguments'
- **Impact:** Data or action. A crafted id makes a tool call go to arbitrary API routes instead of the intended one, and the request is sent with the server's own API key or session cookie. [Source](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-hc99-4w4v-3r4g): Section 2, last sentence, 'traverse to arbitrary REST API routes authenticated with MC_API_KEY / MC_COOKIE'
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [builderz-labs/mission-control repository security advisory GHSA-hc99-4w4v-3r4g — Path traversal bypass of allowed document roots in isDocsPathAllowed() and unsanitized URL path interpolation in mc-mcp-server.cjs (published 2026-12-05)](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-hc99-4w4v-3r4g)
- [builderz-labs/mission-control commit 9be15bb260a769bbf61e5e6cea60d976909a6fd1 — fix(security): path, access-control and webhook destination hardening (#1036) (2026-12-05)](https://github.com/builderz-labs/mission-control/commit/9be15bb260a769bbf61e5e6cea60d976909a6fd1)
- [builderz-labs/mission-control release v2.4.0 — Security Fixes and Maintenance Pass (published 2026-12-05)](https://github.com/builderz-labs/mission-control/releases/tag/v2.4.0)
- [builderz-labs/mission-control scripts/mc-mcp-server.cjs at tag v2.3.0 (Mission Control MCP server, stdio transport)](https://github.com/builderz-labs/mission-control/blob/v2.3.0/scripts/mc-mcp-server.cjs)
- [builderz-labs/mission-control src/lib/config.ts at tag v2.3.0 (memory directory and allowed-prefix defaults)](https://github.com/builderz-labs/mission-control/blob/v2.3.0/src/lib/config.ts)
- [builderz-labs/mission-control repository (self-hosted control plane for AI agents)](https://github.com/builderz-labs/mission-control)
- [builderz-labs/mission-control pull request 1036 — fix(security): path, access-control and webhook destination hardening (merged 2026-12-05)](https://github.com/builderz-labs/mission-control/pull/1036)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
