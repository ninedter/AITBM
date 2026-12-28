# Network-AI up to 7.4.0: the ControlPlane, DashboardServer and WorkTreeDashboard servers offered no authentication, so on a non-loopback bind any network client could read the agents' task tree and logs and, on ControlPlane, every shared blackboard entry (GHSA-wxq3-qcg9-f8w2)

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Network-AI (npm network-ai) up to 7.4.0 with ControlPlane, DashboardServer or WorkTreeDashboard bound to a non-loopback address and no allowedHosts configured, reached by a network peer without credentials; on ControlPlane, a workspace with a shared LockedBlackboard registered. The reporters tested 7.4.0 at commit 9df7eb0. No deployment, organisation, agent or model is identified.

**Outside boundary:** The default 127.0.0.1 bind is not affected by this issue. The unbounded WebSocket buffering (GHSA-vcpg-f7j9-7hrc) and the non-constant-time secret comparison (GHSA-mv6j-6w7m-f6w2), split from the same report, are separate advisories and are not assessed. The CORS defect in the MCP Streamable HTTP server is a separate record. Changing agent state through the dashboards is not claimed; the advisory describes the exposure as read-only. Release 7.4.1 and later were not tested here.

## Observation

The Jovancoding/Network-AI repository advisory GHSA-wxq3-qcg9-f8w2 (published 2026-12-11, severity Moderate, CWE-306, no CVE listed) covers lib/control-plane.ts, lib/dashboard-server.ts and lib/work-tree-dashboard.ts. Their only request checks were a Host check, which returned true for any value on a non-loopback bind without allowedHosts, and an Origin check, which returned true when the header was absent, and start() bound any configured host without refusal or warning. ControlPlane answered a select message with the workspace data, including the blackboard snapshot, pending changes, lock status and orchestrator logs; the other dashboards' /api/snapshot routes sat behind the same checks. The advisory notes that three sibling servers (A2AServer, ApprovalInbox and SwarmTransportServer) had been made to refuse unauthenticated network use in 5.15.5 while the dashboards were not. In the reporters' proof of concept, run on one machine, a ControlPlane bound to 0.0.0.0 completed a WebSocket handshake with an arbitrary Host and no credentials and returned a snapshot containing the committed blackboard value; bound to 127.0.0.1, it answered 403 to an unknown Host. The release notes for 7.4.1 state that the dashboards now take a secret of at least 16 characters and refuse a non-loopback bind without one. The advisory lists network-ai \<= 7.4.0 as affected and 7.4.1 as patched.

### Observed or reported sequence

1. An operator binds a Network-AI dashboard server to a network address, for example 0.0.0.0, without allowedHosts; before 7.4.1 nothing warned that this left it without access control.
2. A network client that is not a browser connects with any Host header and no Origin or credentials, and the Host and Origin checks accept it.
3. The client selects a workspace on ControlPlane, or requests /api/snapshot on another dashboard, and reads the agents' task tree and logs and, on ControlPlane, the contents of the shared blackboard.

### Controls reported as holding

- In the reporters' proof of concept, a ControlPlane bound to 127.0.0.1 refused a handshake with an unknown Host header (403 Forbidden); 127.0.0.1 is the default bind for all three servers.
- The secret requirement added in 7.4.1 is the maintainer's fix and was not independently tested.

## Related records

- Related record: [network-ai-mcp-streamable-server-localhost-cors-reflection-cve-2026-130750](../network-ai-mcp-streamable-server-localhost-cors-reflection-cve-2026-130750/README.md)
- Related record: [aisoc-agents-service-investigation-runs-readable-across-tenants-by-run-id-cve-2026-135212](../aisoc-agents-service-investigation-runs-readable-across-tenants-by-run-id-cve-2026-135212/README.md)
- Related record: [network-ai-approvalinbox-unauthenticated-agent-action-approval-and-queue-read-cve-2026-58482](../network-ai-approvalinbox-unauthenticated-agent-action-approval-and-queue-read-cve-2026-58482/README.md)
- Related record: [network-ai-apsadapter-default-verifier-accepts-any-non-empty-signature-forged-agent-delegation-ghsa-3jf7-33vc-hgf4](../network-ai-apsadapter-default-verifier-accepts-any-non-empty-signature-forged-agent-delegation-ghsa-3jf7-33vc-hgf4/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The Jovancoding/Network-AI repository advisory GHSA-wxq3-qcg9-f8w2 (published 2026-12-11, severity Moderate, no CVE listed) states that the three dashboard servers of the Network-AI agent orchestration framework had no secret option; on a non-loopback bind with no allowedHosts, the Host check accepted every value and non-browser clients send no Origin, so any network peer could connect without credentials, read the live topology, task tree and logs, and on ControlPlane read every blackboard entry, which may hold credentials or intermediate results. In the reporters' local proof of concept on 7.4.0, an unauthenticated WebSocket client on a 0.0.0.0 bind received a workspace snapshot containing the value committed to the blackboard, while the same server on 127.0.0.1 refused an unknown Host with 403. Access is read-only and the default bind is 127.0.0.1. No deployment, exploitation or victim is stated. The case is in scope because the missing check lets an unauthorised principal read the agents' shared state and run logs. Unauthenticated calls accepted by an agent-facing service are routed to Cn-5, and agent state readable outside its intended audience to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Network-AI, blackboard and GHSA-wxq3-qcg9-f8w2; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a repository advisory with a reporter's local proof of concept does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The three dashboard servers had no secret option, while sibling servers in the same product already refused to serve the network without one. [Source](https://github.com/Jovancoding/Network-AI/security/advisories/GHSA-wxq3-qcg9-f8w2): Summary; Details
- **Reach:** Anyone. When a dashboard is bound to a network address, any network peer can connect without credentials. [Source](https://github.com/Jovancoding/Network-AI/security/advisories/GHSA-wxq3-qcg9-f8w2): Summary; Impact
- **Impact:** Data or action. In the reporter's test an unauthenticated connection received a workspace snapshot containing the value stored on the agents' shared blackboard. [Source](https://github.com/Jovancoding/Network-AI/security/advisories/GHSA-wxq3-qcg9-f8w2): Proof of concept
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Jovancoding/Network-AI repository security advisory GHSA-wxq3-qcg9-f8w2 — Dashboard servers (ControlPlane, DashboardServer, WorkTreeDashboard): no authentication on a non-loopback bind (published 2026-12-11)](https://github.com/Jovancoding/Network-AI/security/advisories/GHSA-wxq3-qcg9-f8w2)
- [Network-AI release v7.4.1 — security fixes (published 2026-12-11)](https://github.com/Jovancoding/Network-AI/releases/tag/v7.4.1)
- [Network-AI v7.4.0 source — lib/http-guards.ts, isAllowedHostHeader and isAllowedOriginHeader](https://github.com/Jovancoding/Network-AI/blob/v7.4.0/lib/http-guards.ts)
- [Network-AI README at v7.4.1 — product description (multi-agent orchestrator; shared blackboard with locking across parallel agents)](https://github.com/Jovancoding/Network-AI/blob/v7.4.1/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
