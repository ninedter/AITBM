# Microsoft MCP Gateway before 1.0.0 let any user who could create an adapter or tool reuse the name of an existing Kubernetes workload and then act on it, so one could replace the built-in tool gateway or read and delete another user's MCP workload (GHSA-frpg-5vp2-p974)

**Date:** 2026-10-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Microsoft MCP Gateway on Kubernetes before 1.0.0, meaning deployments built from main before commit f57c4f0 (2026-10-14) that include tool management, or the mcp-gateway and tool-gateway latest images published before 2026-10-14, reached by an authenticated user who may create adapters or tools and holds no administrator role. No deployment, organisation, agent or model is identified.

**Outside boundary:** Users who cannot create adapters or tools are outside the described path. The replacement image had to come from the gateway's configured container registry. The fixed release was not tested here, and the advisory notes that updating does not undo changes already made to a workload.

## Observation

The microsoft/mcp-gateway repository advisory GHSA-frpg-5vp2-p974 (published 2026-10-16, severity high, CWE-639, CWE-706 and CWE-862) describes a name collision between gateway records and Kubernetes objects. Creating an adapter or tool checked for duplicates only in the gateway's own store, so the name toolgateway and names used by the other resource type were accepted; a 409 Conflict from Kubernetes was ignored and the caller became owner of the new record. Update, delete, status, logs and tool call routing then located the Kubernetes object by name only. After creating an adapter named toolgateway, a user could replace the tool gateway's image with another from the configured registry; the replacement kept the service account, which can manage StatefulSets, Services and Pods in the namespace, kept secret environment variables including the gateway shared secret, and kept receiving the tool gateway's traffic. With a name shared between an adapter and a tool, a user could read the other workload's pod logs and status, delete it, and have calls to the colliding tool sent to the other user's adapter. Version 1.0.0 (pull request 110) reserves the name, makes names unique across both types, refuses creation when the object exists and verifies ownership before each operation. Microsoft's CVE-2026-109492 (published 2026-11-10) covers the same product and fixed version with a matching weakness and impact, but neither document names the other, so the link between them is inferred here.

### Observed or reported sequence

1. A user with permission to create adapters or tools, and no administrator role, registers an adapter named toolgateway, or a tool with the same name as another user's adapter.
2. Kubernetes reports that the object already exists; the gateway ignores the conflict and stores a record owned by the caller.
3. The caller updates, reads or deletes their own record, and the gateway applies the operation to the existing object: the tool gateway's image is replaced, or another user's workload is read, deleted or sent the caller's tool calls.

### Controls reported as holding

- The advisory limits the replacement image to the gateway's configured container registry and requires an authenticated user who may create adapters or tools; neither limit prevented the described takeover.
- The ownership checks added in 1.0.0 are the maintainers' fix and were not independently tested.

## Related records

- Related record: [ibm-contextforge-mcp-gateway-slug-collision-tool-dos-cve-2026-18484](../ibm-contextforge-mcp-gateway-slug-collision-tool-dos-cve-2026-18484/README.md)
- Related record: [docker-mcp-gateway-aggregated-server-tool-name-shadowing-cve-2026-76097](../docker-mcp-gateway-aggregated-server-tool-name-shadowing-cve-2026-76097/README.md)
- Related record: [amazon-mcp-gateway-registry-management-api-admin-scope-self-assignment-cve-2026-100307](../amazon-mcp-gateway-registry-management-api-admin-scope-self-assignment-cve-2026-100307/README.md)
- Related record: [vscode-agent-create-and-run-task-label-collision-skips-approval-cve-2026-139930](../vscode-agent-create-and-run-task-label-collision-skips-approval-cve-2026-139930/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The microsoft/mcp-gateway repository advisory GHSA-frpg-5vp2-p974 (published 2026-10-16, severity high, no CVE listed) states that the gateway deployed adapters and tools as Kubernetes objects named after the resource, in the namespace that also holds its built-in tool gateway, and checked for duplicate names only in its own store. When Kubernetes answered that the object already existed, the conflict was ignored and a record owned by the caller was stored; later updates, deletes, status and log reads and tool call routing found the object by name after checking only the caller's own record. A user without an administrator role could therefore replace the tool gateway's container image, or read the logs of and delete another user's workload. The case is in scope because the failed check governs who controls the workloads that run and route MCP tool calls, and because those workloads are the MCP tool surface. Gaining the tool gateway's service account and secrets is routed to Cn-2, and reaching another user's adapter or tool to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms toolgateway, CVE-2026-109492 and GHSA-frpg-5vp2-p974; that search is a dated negative, not universal absence. Other MCP gateways appear there, but not this product. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The gateway checked the caller's access to their own record, then acted on whatever Kubernetes object had that name without checking who owned the object. [Source](https://github.com/microsoft/mcp-gateway/security/advisories/GHSA-frpg-5vp2-p974): Details, third bullet
- **Reach:** Account or added item. Any authenticated user who can create adapters or tools could do this, and no administrator role is needed. [Source](https://github.com/microsoft/mcp-gateway/security/advisories/GHSA-frpg-5vp2-p974): Impact, opening sentences
- **Impact:** Full control. The user could replace the built-in tool gateway's container image, and the replacement kept its service account, secrets and traffic. [Source](https://github.com/microsoft/mcp-gateway/security/advisories/GHSA-frpg-5vp2-p974): Impact, paragraph 'Take over the built-in tool gateway'
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [microsoft/mcp-gateway repository security advisory GHSA-frpg-5vp2-p974 — Kubernetes name collisions allow takeover of the built-in tool gateway and access to other users' workloads (published 2026-10-16)](https://github.com/microsoft/mcp-gateway/security/advisories/GHSA-frpg-5vp2-p974)
- [microsoft/mcp-gateway pull request 110 — Verify deployment ownership for adapters and tools (merged 2026-10-14)](https://github.com/microsoft/mcp-gateway/pull/110)
- [CVE-2026-109492 record — Microsoft MCP Gateway Elevation of Privilege Vulnerability (CNA Microsoft, published 2026-11-10)](https://cveawg.mitre.org/api/cve/CVE-2026-109492)
- [Microsoft Security Response Center — CVE-2026-109492, Microsoft MCP Gateway Elevation of Privilege Vulnerability (released 2026-11-10)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-109492)
- [MCP Gateway README at v1.0.0 — product description, key concepts and access rules](https://github.com/microsoft/mcp-gateway/blob/v1.0.0/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
