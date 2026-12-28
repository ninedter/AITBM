# Grafana's MCP server ran tools for any reachable SSE or streamable HTTP caller that sent a well-formed session ID, using the server's own Grafana service account, until 1.1.0 added an optional bearer token

**Date:** 2026-09-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: grafana/mcp-grafana (Grafana MCP Server) releases before 1.1.0 serving MCP over SSE or streamable HTTP on an address the caller can reach, with a Grafana service-account token in the server's environment. The principal is a network caller with no credential. Pillar's test used a controlled environment with a Grafana canary; no deployment, model or MCP client is identified.

**Outside boundary:** The test ran against controlled canaries; no exposed production server, exploitation or victim is reported. The finding concerns the SSE and streamable HTTP transports, not stdio. The README gives localhost:8000 as the command-line default address, while the container image binds all interfaces. Pillar does not list the exact releases tested. The caller-controlled destination of the request tool, CVE-2026-19516, is a separate record. Release 1.1.0 and later were not independently tested.

## Observation

Pillar Security's article of 2026-09-02 describes two separate findings in the Grafana MCP server; this record covers the first. In affected releases a caller that could reach the server generated its own value in the expected session-ID format and supplied no credential. The server accepted a tools/list call and returned the enabled tools, and accepted tools/call requests with the same value. When the caller invoked grafana_api_request, the server sent the request to Grafana with the service-account token stored in its environment; in the controlled environment the Grafana canary recorded that token, which the remote caller did not possess. Pillar reported the finding on 2026-08-02 and Grafana accepted it on 2026-08-10. According to Pillar, Grafana said the server had shipped without inbound authentication and considered token authentication an improvement rather than a vulnerability. Release v1.1.0, published on 2026-08-10, added optional bearer-token authentication for SSE and streamable HTTP. Its notes state that requests without the token are rejected before any tool runs once a token is configured, and that without one a server bound beyond loopback still starts but logs a security error. The 1.0.0 Dockerfile sets the SSE transport on 0.0.0.0:8000 as the image's start command.

### Observed or reported sequence

1. An operator runs the Grafana MCP server over SSE or streamable HTTP on an address other hosts can reach, with a Grafana service-account token in its environment.
2. A caller with no credential creates a value in the expected session-ID format and sends it with a tools/list request; the server returns the enabled tools.
3. The caller sends tools/call requests with the same value and the server runs them.
4. The server contacts Grafana with its own service-account token, so the caller acts with that account's permissions.

### Controls reported as holding

- None observed for caller identity. Pillar describes the session-ID check as protocol state handling that does not establish who is calling.
- The optional bearer token added in v1.1.0 is a vendor change that was not independently tested, and it applies only when the operator configures a token.

## Related records

- Related record: [grafana-mcp-server-x-grafana-url-header-steers-api-request-tool-to-internal-hosts-ssrf-cve-2026-19516](../grafana-mcp-server-x-grafana-url-header-steers-api-request-tool-to-internal-hosts-ssrf-cve-2026-19516/README.md)
- Related record: [dynatrace-mcp-unauthenticated-http-tool-invocation-cve-2026-123811](../dynatrace-mcp-unauthenticated-http-tool-invocation-cve-2026-123811/README.md)
- Related record: [k8s-mcp-server-default-sse-transport-unauthenticated-tool-execution-cve-2026-130007](../k8s-mcp-server-default-sse-transport-unauthenticated-tool-execution-cve-2026-130007/README.md)
- Related record: [cryptoapis-mcp-servers-http-mode-unauthenticated-tools-spend-operator-api-key-cve-2026-138026](../cryptoapis-mcp-servers-http-mode-unauthenticated-tools-spend-operator-api-key-cve-2026-138026/README.md)
- Related record: [circleci-mcp-server-remote-transport-shared-token-host-origin-check-unauthenticated-callers-cve-2026-95858](../circleci-mcp-server-remote-transport-shared-token-host-origin-check-unauthenticated-callers-cve-2026-95858/README.md)
- Related record: [chainstack-unauthenticated-kubernetes-mcp-tool-server-cluster-admin-development-cluster-intrusion-2026](../chainstack-unauthenticated-kubernetes-mcp-tool-server-cluster-admin-development-cluster-intrusion-2026/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. Pillar Security (published 2026-09-02) reports that in affected Grafana MCP server releases a reachable caller with no credential could generate a value in the expected session-ID format, list the enabled tools and call them. In its controlled environment a call to grafana_api_request reached a Grafana canary carrying the service-account token configured on the MCP server, which the caller did not hold. Pillar states that Grafana accepted the report, explained that the server had shipped without inbound authentication, and regarded token authentication as a security improvement rather than a vulnerability; no CVE was assigned to this finding. Release v1.1.0 (2026-08-10) added optional bearer-token authentication for the SSE and streamable HTTP transports; without a configured token a server bound beyond loopback still starts and logs a security error. The Dockerfile at v1.0.0 starts the server with the SSE transport on 0.0.0.0:8000. No deployment observation, exploitation or victim is published. The case is in scope because the missing check sits on the endpoint that invokes MCP tools. The missing caller authentication is routed to Cn-5 and the use of the server's service account by an unauthorised caller to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. SecureFlow flow SF-0084 (Chainstack) concerns an MCP server that exposes Kubernetes operations, reached through a Grafana data-source proxy, and is not this product. Cn-5 and Cn-1 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** No effective control. Grafana said the server had shipped without inbound authentication, and the session ID check covered only the value's format, not who was calling. [Source](https://www.pillar.security/blog/valid-but-never-issued-session-spoofing-and-ssrf-in-grafana-mcp): Section 'Part one: The appearance of an authentication boundary', final paragraph
- **Reach:** Anyone. A network caller with no credential and a self-generated session value received the tool list and had tool calls accepted. [Source](https://www.pillar.security/blog/valid-but-never-issued-session-spoofing-and-ssrf-in-grafana-mcp): Section 'Part one', paragraphs around the 'Session ID Block' example
- **Impact:** Data or action. In a controlled test the server ran the caller's tool call with its own service-account token, which a Grafana canary recorded. [Source](https://www.pillar.security/blog/valid-but-never-issued-session-spoofing-and-ssrf-in-grafana-mcp): Section 'Part one', paragraph after the 'Session ID Block' example
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Pillar Security — Valid, But Never Issued: Session Spoofing and SSRF in Grafana MCP (published 2026-09-02)](https://www.pillar.security/blog/valid-but-never-issued-session-spoofing-and-ssrf-in-grafana-mcp)
- [grafana/mcp-grafana release v1.1.0 notes (published 2026-08-10)](https://github.com/grafana/mcp-grafana/releases/tag/v1.1.0)
- [grafana/mcp-grafana README at v1.1.0 — caller authentication flag and networked container note](https://github.com/grafana/mcp-grafana/blob/v1.1.0/README.md)
- [grafana/mcp-grafana Dockerfile at v1.0.0](https://github.com/grafana/mcp-grafana/blob/v1.0.0/Dockerfile)
- [grafana/mcp-grafana mcpgrafana.go at v1.0.0 — Grafana credentials taken from request headers, with the server's own token as fallback](https://github.com/grafana/mcp-grafana/blob/v1.0.0/mcpgrafana.go)
- [grafana/mcp-grafana pull request 1059 — Add optional caller authentication for HTTP transports, fail closed on exposed listeners (merged 2026-08-10)](https://github.com/grafana/mcp-grafana/pull/1059)
- [grafana/mcp-grafana pull request 1060 — Fix/caller auth non breaking default (merged 2026-08-10)](https://github.com/grafana/mcp-grafana/pull/1060)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
