# OpenShell's agent sandbox let a workload call MCP tools and GraphQL operations its network policy denied, because the proxy and the service read the same request differently (0.0.37 to 0.1.12, GHSA-g344-x5pr-jph6, GHSA-3wpq-8cfx-pc7f)

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenShell sandboxes at 0.0.37 through 0.1.12 whose network policy allows a service but restricts the MCP tools, JSON-RPC methods or GraphQL operations and fields a workload may use, in front of a service that ignores letter case in field or parameter names or gives URL parameters precedence over the body. The first affected version for JSON-RPC and MCP is 0.0.72, and for GraphQL over WebSocket 0.0.39. No deployment, agent or model is identified.

**Outside boundary:** These are maintainer advisories; neither reports exploitation or a victim, and neither publishes the test requests or output. A service that matches names exactly and also takes the GraphQL operation only from the body meets neither stated condition. The impact depends on the rights of the account used at the service. The six path, method, tunnel and reload bypasses in NVIDIA's November 2026 bulletin are earlier defects in other parts of the same policy enforcement layer and have their own record. The fixed release is not independently tested.

## Observation

The OpenShell maintainers published two advisories on 2026-12-16, both rated critical with CVSS 3.1 9.6. GHSA-g344-x5pr-jph6, credited to lzrsnvrd, states that a sandboxed workload could call an MCP tool or run a GraphQL operation that the policy denies when the service ignores letter case in JSON field names, or in GraphQL query parameter names, because the proxy then reads the request differently from the service. It affects GraphQL over HTTP from 0.0.37, GraphQL over WebSocket from 0.0.39, and JSON-RPC and MCP from 0.0.72, all through 0.1.12. In the tested MCP configuration the workload could read and delete protected records. GHSA-3wpq-8cfx-pc7f, credited to imdadvs, states that the proxy checked only the body of a GraphQL POST request, while some services give parameters in the URL precedence, so a different operation ran with the rights of the upstream account. It affects 0.0.37 through 0.1.12 and was confirmed on 0.1.7 and 0.1.12. In one tested configuration the workload could read and delete protected records; in a second, where the policy limited only operation types and already allowed reads, the maintainers scored the issue 7.7. Release 0.1.13 rejects ambiguous or repeated protocol fields before forwarding, in both enforce and audit modes, and rejects GraphQL POST requests that carry operation parameters in the URL.

### Observed or reported sequence

1. An operator lets a sandboxed agent reach a service but uses the network policy to deny certain MCP tools or GraphQL operations.
2. The workload in the sandbox writes a protocol field name in a different letter case, or puts a GraphQL operation in the URL of a POST request whose body names a permitted one.
3. The OpenShell proxy classifies the request from the reading it understands and forwards it.
4. The service acts on the other reading and runs the denied tool or operation with the rights of the account OpenShell uses there.

### Controls reported as holding

- None for the described requests. Each advisory states that the policy was bypassed in the tested configuration; GHSA-g344-x5pr-jph6 adds that the impact depends on the permissions of the account used at the service.
- Release 0.1.13 is listed as the first stable release with the fix; it was not independently tested and is not an observed held control.

## Related records

- Related record: [nvidia-openshell-l7-network-policy-enforcement-bypasses-november-2026-bulletin](../nvidia-openshell-l7-network-policy-enforcement-bypasses-november-2026-bulletin/README.md)
- Related record: [nvidia-openshell-inference-interception-parser-chunked-request-resource-exhaustion-cve-2026-100982](../nvidia-openshell-inference-interception-parser-chunked-request-resource-exhaustion-cve-2026-100982/README.md)
- Related record: [nvidia-openshell-sandbox-ssh-shared-handshake-secret-and-unverified-host-key-november-2026-bulletin](../nvidia-openshell-sandbox-ssh-shared-handshake-secret-and-unverified-host-key-november-2026-bulletin/README.md)
- Related record: [nono-linux-seccomp-notification-race-approved-address-swap-unix-socket-and-proxy-policy-bypass-ghsa-vwvh-p2j9-535r](../nono-linux-seccomp-notification-race-approved-address-swap-unix-socket-and-proxy-policy-bypass-ghsa-vwvh-p2j9-535r/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. Two ai-openshell/openshell repository advisories published on 2026-12-16, GHSA-g344-x5pr-jph6 and GHSA-3wpq-8cfx-pc7f (both severity critical, no CVE listed), describe a sandboxed workload running MCP tools or GraphQL operations that the OpenShell network policy denies. In both, the policy proxy classified a request from one reading of it while the service acted on another. The first concerns field names written in a different letter case, which some services accept; the second concerns GraphQL operations placed in the URL of a POST request whose body alone was checked. The control (tool- and operation-level policy), the actor (a workload inside the sandbox), the last affected version and the fixed version are common to both; the trick used, the protocols covered and the condition on the service differ. Each advisory states that in its tested configuration the workload could read and delete protected records, without publishing requests or output. The case is in scope because the bypassed control limits which MCP tools and operations a sandboxed agent may use. The scope failure is routed to Cn-1 and the use of denied tools to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (OpenShell appears there only as the sandbox in an NVIDIA NemoClaw case about Ollama); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer's description of its own test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. OpenShell checked the GraphQL operation in the request body, while the server could run a different operation taken from the URL, which was not checked. [Source](https://github.com/ai-openshell/openshell/security/advisories/GHSA-3wpq-8cfx-pc7f): Summary and impact, first and second paragraphs
- **Reach:** Account or added item. The request comes from a workload already running inside the OpenShell sandbox. [Source](https://github.com/ai-openshell/openshell/security/advisories/GHSA-3wpq-8cfx-pc7f): Summary and impact, first paragraph
- **Impact:** Data or action. In the tested configuration that restricted operations and fields, the sandboxed workload could read and delete protected records despite the policy. [Source](https://github.com/ai-openshell/openshell/security/advisories/GHSA-3wpq-8cfx-pc7f): Summary and impact, third paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ai-openshell/openshell repository security advisory GHSA-g344-x5pr-jph6 — MCP and GraphQL L7 policy bypass via case-variant JSON keys (published 2026-12-16)](https://github.com/ai-openshell/openshell/security/advisories/GHSA-g344-x5pr-jph6)
- [ai-openshell/openshell repository security advisory GHSA-3wpq-8cfx-pc7f — GraphQL POST requests are classified from the body only (published 2026-12-16)](https://github.com/ai-openshell/openshell/security/advisories/GHSA-3wpq-8cfx-pc7f)
- [ai-openshell/openshell release v0.1.13 (published 2026-12-16)](https://github.com/ai-openshell/openshell/releases/tag/v0.1.13)
- [ai-openshell/openshell README (product description and repository move; read 2026-12-24, describes the current 0.1.x line)](https://github.com/ai-openshell/openshell)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
