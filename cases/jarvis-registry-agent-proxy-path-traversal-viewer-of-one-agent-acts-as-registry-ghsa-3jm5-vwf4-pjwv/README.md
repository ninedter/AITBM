# Jarvis Registry's agent proxy joined the caller's path to an agent's address without normalising it, so a user allowed to view one federated agent could reach other projects and agents with the registry's own cloud credentials

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Jarvis Registry asc0.3.0 to asc0.5.24 with at least one A2A agent imported by an Azure AI Foundry federation (asc0.5.3 and later) or by an AWS Bedrock AgentCore federation in JWT inbound-auth mode, and a non-admin user who holds the a2a-proxy-ops scope, granted by default, and VIEW on such an agent. No deployment, organisation, model or agent is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, exploitation or victim is stated. The advisory states that the credential itself is not disclosed, that AgentCore agents using IAM inbound auth are not affected, and that the A2A JSON-RPC route and the MCP proxy routes are not affected because they take no path from the caller. What a caller could do on Azure depends on the roles given to the federation identity. The registry's other advisories published the same day are separate defects. The fixed release was not independently tested.

## Observation

The Jarvis Registry maintainers published GHSA-3jm5-vwf4-pjwv on 2026-12-14 (severity high, CVSS 3.1 8.5, CWE-22 and CWE-441, no CVE listed). The proxy route /proxy/a2a/{agent_path}/{http_json_path} joined the caller's path to the agent's address; the HTTP client then resolved parent-directory segments, so the request left the agent's own path but stayed on the provider's host. The credential guard added in asc0.5.24 checked the host and not the path, and the permission check covered only the agent named in the URL. A user with VIEW on one Azure AI Foundry agent could therefore send GET, POST, PUT or DELETE requests to other projects on the same account with the federation identity's roles and read the responses. The maintainers state that, depending on those roles, this includes reading other agents, threads, messages and files, invoking agents, and creating, changing or deleting resources, and that Azure attributes the requests to the registry. For AWS Bedrock AgentCore the reach is limited to invoking other runtimes that accept the same issuer and audience. The reporter reproduced the published steps up to the credential step in an isolated lab with no Azure identity, and the address resolution was confirmed against httpx 0.28.1. The source at tag asc0.5.24 shows the unnormalised join. The maintainers list asc0.3.0 to asc0.5.24 as affected and asc0.6.0 as patched; the release notes say agent proxy paths are now validated before forwarding.

### Observed or reported sequence

1. A federation imports an agent from Azure AI Foundry or AWS Bedrock AgentCore into the registry, and an ordinary user is given VIEW on that one agent (advisory, Prerequisites and Impact).
2. The user calls the agent proxy route with encoded parent-directory segments after the agent's path (Proof of concept, step 2).
3. The registry checks VIEW on the named agent, joins the path to the agent's address and attaches its federation credential; the guard added in asc0.5.24 does not stop this, because the host is still the provider's (Root cause, items 1 to 4).
4. The HTTP client resolves the segments and sends the request to another project or runtime on the same host, and the registry returns the response to the user.

### Controls reported as holding

- The advisory states that a user without VIEW on the named agent receives 403, that the credential is not disclosed to the caller, and that the guard added in asc0.5.24 still refused hosts other than the provider's. None of these stopped a request to another path on the same host.
- The maintainers list asc0.6.0 as patched and give interim measures (rejecting such paths at the ingress, removing the proxy scope from non-admin roles, narrowing the federation identity's roles); none was independently tested.

## Related records

- Related record: [jarvis-registry-agent-proxy-forwards-caller-bearer-token-to-registered-agents-ghsa-vg93-42jj-v544](../jarvis-registry-agent-proxy-forwards-caller-bearer-token-to-registered-agents-ghsa-vg93-42jj-v544/README.md)
- Related record: [jarvis-registry-registered-mcp-server-and-agent-urls-no-destination-check-internal-ssrf-ghsa-cxxh-9rrg-vwp2](../jarvis-registry-registered-mcp-server-and-agent-urls-no-destination-check-internal-ssrf-ghsa-cxxh-9rrg-vwp2/README.md)
- Related record: [ibm-contextforge-mcp-gateway-a2a-agent-update-state-delete-routes-ignore-api-token-team-scope-cve-2026-156321](../ibm-contextforge-mcp-gateway-a2a-agent-update-state-delete-routes-ignore-api-token-team-scope-cve-2026-156321/README.md)
- Related record: [aws-agentcore-starter-toolkit-iam-cross-agent-memory](../aws-agentcore-starter-toolkit-iam-cross-agent-memory/README.md)
- Related record: [jarvis-registry-changed-agent-or-federation-address-sends-agentcore-and-azure-tokens-to-user-chosen-host-ghsa-j86w-479p-j54h](../jarvis-registry-changed-agent-or-federation-address-sends-agentcore-and-azure-tokens-to-user-chosen-host-ghsa-j86w-479p-j54h/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The ascending-llc/jarvis-registry repository advisory GHSA-3jm5-vwf4-pjwv (published 2026-12-14, severity high, no CVE listed) states that the A2A HTTP+JSON proxy appended the caller's path to the agent's base URL without normalising it and checked VIEW permission only on the agent named in the URL. With parent-directory segments, a user allowed to view one agent imported from Azure AI Foundry or AWS Bedrock AgentCore could send requests to other paths on the provider's host, and the registry attached its federation credential without checking the path; the guard added in asc0.5.24 checked only the host. For Azure AI Foundry the maintainers describe read and write access to every project on the account within the federation identity's roles, including other agents, threads and messages; for AgentCore they describe invoking other runtimes. The reporter reproduced the request in a lab without an Azure identity, up to the credential step; the provider's answer was not observed, and the AgentCore path was assessed from source only. No deployment, exploitation or victim is reported. The case is in scope because the missing check guards a route that invokes agents and because the resources it exposes include other agents' threads, messages and files. The boundary is routed to Cn-2 (a caller acting with the registry's authority) and Cn-1 (requests leaving the permitted agent's path), as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a partial lab reproduction does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. View permission was checked only for the agent named in the address and the credential guard checked only the host, so nothing checked the caller's parent-directory path. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-3jm5-vwf4-pjwv): Details, Root cause, items 1, 3 and 4
- **Reach:** Account or added item. The caller needs an ordinary signed-in account with the default proxy scope and view permission on one federated agent. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-3jm5-vwf4-pjwv): Summary; Proof of concept, Prerequisites
- **Impact:** Data or action. The caller can send read, change and delete requests to other projects on the same Azure account with the registry's credentials and read the responses. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-3jm5-vwf4-pjwv): Summary; Impact, Consequence, Azure AI Foundry item
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ascending-llc/jarvis-registry repository security advisory GHSA-3jm5-vwf4-pjwv — Path traversal in the A2A HTTP+JSON proxy lets users with VIEW on one federated agent send authenticated provider requests as the registry (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-3jm5-vwf4-pjwv)
- [ascending-llc/jarvis-registry source at tag asc0.5.24 — proxy routes, HTTP+JSON agent proxy](https://github.com/ascending-llc/jarvis-registry/blob/asc0.5.24/registry/src/registry/api/proxy_routes.py#L1000)
- [ascending-llc/jarvis-registry release asc0.6.0 (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/releases/tag/asc0.6.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
