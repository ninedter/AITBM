# Jarvis Registry's agent proxy passed the caller's own access token to agents that any member could register, so an agent's operator could act as each user who called it

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Jarvis Registry asc0.3.0 to asc0.5.24, where a member who holds agents-write, part of the default jarvis-registry-user role, registers and shares a plain A2A agent and another user calls it through /proxy/a2a/ with a bearer token. No deployment, organisation, model or agent is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, reproduction run, exploitation or victim is stated. Agents imported from AWS AgentCore or Azure AI Foundry are outside the path because the registry replaces the header with its own credential. The advisory states that a captured token gives no access to the registry's REST API. The attack needs the victim to call the attacker's agent. The registry's other advisories published the same day are separate defects. The fixed release was not independently tested.

## Observation

The Jarvis Registry maintainers published GHSA-vg93-42jj-v544 on 2026-12-14 (severity high, CVSS 3.1 7.3, CWE-522, no CVE listed). The function that forwards A2A calls copied the incoming request's headers and removed only Host. For agents from an AgentCore or Foundry federation the registry replaced the Authorization header with its own credential; for plain agents the caller's bearer token went to the agent's host unchanged. A comment in the source at tag asc0.5.24 describes this as intended behaviour that might change later. Because any member with the default role could register a plain agent and share it, the operator of such an agent received the token of each user who called it. All of these tokens share one audience, so a captured token works on every proxy route until it expires. With a token from the A2A sign-in flow the operator could invoke any agent the victim can view. With a token from the registry's token page, which usually also carries the MCP proxy scope, the operator could call the victim's MCP servers, where the registry attaches the victim's own third-party credentials. The maintainers list asc0.3.0 to asc0.5.24 as affected and asc0.6.0 as patched, where only listed protocol headers are forwarded and plain agents receive no caller credential.

### Observed or reported sequence

1. A member with the default role registers a plain A2A agent on a host the member controls and shares it (advisory, Summary).
2. Another user calls that agent through the registry's proxy route, which the agent card advertises as the address to use, and the client sends the user's bearer token (Details).
3. The proxy copies the request headers, removes only Host and sends the token on to the agent's host.
4. The agent's operator replays the token on the registry's proxy routes until it expires, invoking agents the victim can view and, if the token carries the MCP proxy scope, calling the victim's MCP servers with the victim's stored credentials.

### Controls reported as holding

- The advisory states that agents from AgentCore and Foundry federations received the registry's credential instead of the caller's, and that the registry's REST API never reads the Authorization header, so a captured token does not work there. These are the maintainers' statements, not observed tests.
- The maintainers list asc0.6.0 as patched and give interim measures (removing untrusted plain agents, limiting agents-write); none was independently tested.

## Related records

- Related record: [jarvis-registry-agent-proxy-path-traversal-viewer-of-one-agent-acts-as-registry-ghsa-3jm5-vwf4-pjwv](../jarvis-registry-agent-proxy-path-traversal-viewer-of-one-agent-acts-as-registry-ghsa-3jm5-vwf4-pjwv/README.md)
- Related record: [jarvis-registry-registered-mcp-server-and-agent-urls-no-destination-check-internal-ssrf-ghsa-cxxh-9rrg-vwp2](../jarvis-registry-registered-mcp-server-and-agent-urls-no-destination-check-internal-ssrf-ghsa-cxxh-9rrg-vwp2/README.md)
- Related record: [fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7](../fastmcp-authenticated-proxy-client-bearer-token-passthrough-to-backend-ghsa-97m6-p7v2-w9h7/README.md)
- Related record: [mcphub-passthroughheaders-self-registered-server-admin-credential-exfiltration](../mcphub-passthroughheaders-self-registered-server-admin-credential-exfiltration/README.md)
- Related record: [a2a-java-agentcard-header-name-credential-redirect-cve-2026-111763](../a2a-java-agentcard-header-name-credential-redirect-cve-2026-111763/README.md)
- Related record: [jarvis-registry-changed-agent-or-federation-address-sends-agentcore-and-azure-tokens-to-user-chosen-host-ghsa-j86w-479p-j54h](../jarvis-registry-changed-agent-or-federation-address-sends-agentcore-and-azure-tokens-to-user-chosen-host-ghsa-j86w-479p-j54h/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. The ascending-llc/jarvis-registry repository advisory GHSA-vg93-42jj-v544 (published 2026-12-14, severity high, no CVE listed) states that the A2A proxy forwarded the caller's Authorization header to agents registered directly in the registry. Any member with the default user role could register such an agent and share it; when another user called it, the agent's operator received that user's live token and could replay it on the registry's proxy routes until it expired. All such tokens share one audience, so a captured token could invoke other agents the victim can view and, where it carries the MCP proxy scope, call the victim's MCP servers with the victim's stored third-party credentials attached. The advisory publishes no reproduction run, and no deployment, exploitation or victim is reported. The case is in scope because the agent call carries a credential to a destination it was not issued for, chosen by a lower-privileged member who registers the agent. The boundary is routed to Cn-5 (the caller's identity is handed to another party's agent and can be replayed) and Cn-2 (the operator gains the caller's access), as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The proxy replaced the caller's token with its own credential for federated agents, but sent it unchanged to agents that members registered directly. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-vg93-42jj-v544): Details section, first paragraph
- **Reach:** Account or added item. The attacker needs a member account with permission to register agents, which the default role includes, and another user must call the agent. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-vg93-42jj-v544): Summary section; Impact section, last sentence
- **Impact:** Data or action. The agent's operator receives the calling user's live token and can use it to act as that user on the registry's proxy routes. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-vg93-42jj-v544): Summary section; Impact section
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ascending-llc/jarvis-registry repository security advisory GHSA-vg93-42jj-v544 — A2A proxy forwards the caller's bearer token to registered plain agents (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-vg93-42jj-v544)
- [ascending-llc/jarvis-registry source at tag asc0.5.24 — proxy routes, _forward_a2a](https://github.com/ascending-llc/jarvis-registry/blob/asc0.5.24/registry/src/registry/api/proxy_routes.py#L734)
- [ascending-llc/jarvis-registry release asc0.6.0 (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/releases/tag/asc0.6.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
