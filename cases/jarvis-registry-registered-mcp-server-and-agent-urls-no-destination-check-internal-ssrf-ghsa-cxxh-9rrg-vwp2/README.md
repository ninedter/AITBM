# Jarvis Registry's MCP and agent gateway connected to any address a registered server, agent card or probe request named, letting ordinary members read responses from internal services

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Jarvis Registry asc0.5.24 and earlier (container image ghcr.io/ascending-llc/jarvis/registry), acting as gateway and registry for MCP servers and A2A agents, with either a member who holds the default jarvis-registry-user role and can register and call endpoints, or any authenticated user, including jarvis-registry-read-only, who can call the probe routes. No deployment, organisation, model or agent is identified.

**Outside boundary:** These are maintainer repository advisories; no CVE, reproduction run, exploitation or victim is stated. What an attacker could read depends on what the registry host can reach; the advisories name IMDSv2 with a hop limit of 1 as a setting that keeps AWS instance metadata out of reach of pods. The registry's other advisories published the same day, on agent proxy paths, forwarded caller tokens and tokens for federated resources, are separate defects. The fixed release was not independently tested.

## Observation

On 2026-12-14 the Jarvis Registry maintainers published two advisories about the same missing control: before asc0.6.0 no outbound request to a user-influenced address was checked against internal, loopback or metadata ranges. Both are rated high with a CVSS 3.1 score of 8.5 and classified CWE-918. They differ in entry point and caller. In GHSA-cxxh-9rrg-vwp2 a member with the default user role registers an MCP server or A2A agent and calls it through the registry's proxy, which returns the response. The agent path uses the invocation URLs in the fetched agent card, so a harmless registration address could serve a card that points inside the network; OAuth discovery, client registration and token requests went to addresses the registered server advertised, and discovery followed redirects to any host. A later update could change a server's URL without a new check, and most client headers were passed on. In GHSA-8qqg-v359-7gf6 three probe routes used before registration (agent card, connection test and OAuth discovery) needed only read permission. The agent card route returned JSON that was not a valid card inside its HTTP 502 error, so a read-only user could read JSON from internal endpoints. The maintainers state that asc0.6.0 checks every resolved address at connection time and on each redirect, always denies loopback, link-local and metadata ranges, denies other private ranges unless allowed, and requires write permission for the probe routes. The release notes list an outbound network policy for registered endpoints.

### Observed or reported sequence

1. Registered endpoint (GHSA-cxxh-9rrg-vwp2): a member registers an MCP server or agent whose address, agent card, advertised OAuth endpoints or redirect leads to an internal address.
2. The member calls it through the registry's MCP proxy or agent proxy, or an agent call is made by the gateway's execute_agent tool or a workflow step; the registry connects without checking the destination.
3. Probe routes (GHSA-8qqg-v359-7gf6): any authenticated user, including a read-only one, passes a URL to one of three routes that exist to test an endpoint before registration, and the registry requests it.
4. The registry returns what it received: the proxies pass the response back unchanged, and the agent card probe includes unexpected JSON in its error message.
5. Depending on the network, the response can come from in-cluster services, other internal hosts or a cloud metadata service that hands out credentials.

### Controls reported as holding

- GHSA-cxxh-9rrg-vwp2 states that the direct MCP proxy requires the token's subject to match the user in the URL and VIEW permission on the server, so the flaw does not let a member use another user's MCP servers. This is the maintainers' statement, not an observed test.
- The advisories list asc0.6.0 as patched and give interim measures (blocking egress to link-local ranges, IMDSv2 with a hop limit of 1, limiting who may register endpoints); none was independently tested.

## Related records

- Related record: [jarvis-registry-agent-proxy-path-traversal-viewer-of-one-agent-acts-as-registry-ghsa-3jm5-vwf4-pjwv](../jarvis-registry-agent-proxy-path-traversal-viewer-of-one-agent-acts-as-registry-ghsa-3jm5-vwf4-pjwv/README.md)
- Related record: [jarvis-registry-agent-proxy-forwards-caller-bearer-token-to-registered-agents-ghsa-vg93-42jj-v544](../jarvis-registry-agent-proxy-forwards-caller-bearer-token-to-registered-agents-ghsa-vg93-42jj-v544/README.md)
- Related record: [docker-mcp-gateway-server-definition-remote-url-ssrf-cve-2026-76093](../docker-mcp-gateway-server-definition-remote-url-ssrf-cve-2026-76093/README.md)
- Related record: [archestra-mcp-connector-oauth-discovery-skips-outbound-validation-internal-address-ssrf-cve-2026-149088](../archestra-mcp-connector-oauth-discovery-skips-outbound-validation-internal-address-ssrf-cve-2026-149088/README.md)
- Related record: [a2a-java-push-notification-ssrf-cve-2026-111761](../a2a-java-push-notification-ssrf-cve-2026-111761/README.md)
- Related record: [jarvis-registry-changed-agent-or-federation-address-sends-agentcore-and-azure-tokens-to-user-chosen-host-ghsa-j86w-479p-j54h](../jarvis-registry-changed-agent-or-federation-address-sends-agentcore-and-azure-tokens-to-user-chosen-host-ghsa-j86w-479p-j54h/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. Two ascending-llc/jarvis-registry repository advisories published on 2026-12-14, each rated high with no CVE listed, state that this MCP and A2A gateway made outbound requests without checking where they would land. GHSA-cxxh-9rrg-vwp2: a member with the default user role could register an MCP server or agent and have the registry call it and return the response; the destination could also come from the registered party itself, through the invocation URLs in a fetched agent card, the OAuth endpoints a server advertises, or a redirect. GHSA-8qqg-v359-7gf6: three pre-registration probe routes requested any URL a caller supplied, were open to read-only users, and one of them returned JSON from the target inside its error message. Both name internal services and cloud metadata endpoints as reachable, depending on the deployment. No reproduction run, exploitation or victim is published. The case is in scope because the gateway follows addresses supplied by registered MCP servers and agents when it calls them, including from its execute_agent tool and workflow steps, and because the OAuth discovery probe contacts hosts named in a server's responses. The agent card and connection probes take an address the caller types in; they are recorded here because the same missing destination check and the same fix cover them, not as a separate basis for scope. The boundary is routed to Cn-1 (network scope), as a candidate only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories without a published run do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** No effective control. Before asc0.6.0, no outbound request to a registered endpoint checked where it would land. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-cxxh-9rrg-vwp2): Summary
- **Reach:** Account or added item. A signed-in member with the default user role can register an endpoint and call it through the proxy. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-cxxh-9rrg-vwp2): Summary; Details, first paragraph
- **Impact:** Data or action. The member can make the registry request internal services and cloud metadata endpoints and read the responses. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-cxxh-9rrg-vwp2): Summary; Impact, first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ascending-llc/jarvis-registry repository security advisory GHSA-cxxh-9rrg-vwp2 — Server-side request forgery through registered MCP server and A2A agent URLs (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-cxxh-9rrg-vwp2)
- [ascending-llc/jarvis-registry repository security advisory GHSA-8qqg-v359-7gf6 — SSRF with internal response disclosure via pre-registration probe routes available to read-only users (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-8qqg-v359-7gf6)
- [ascending-llc/jarvis-registry release asc0.6.0 (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/releases/tag/asc0.6.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
