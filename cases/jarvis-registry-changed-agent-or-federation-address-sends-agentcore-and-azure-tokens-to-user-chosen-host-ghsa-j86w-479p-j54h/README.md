# Jarvis Registry up to asc0.5.23: users who could edit an imported agent or MCP server, or add a federation, could point it at their own host and receive the registry's AgentCore or Azure token (GHSA-j86w-479p-j54h, GHSA-fmgq-mr8w-8j6c)

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Jarvis Registry, a gateway and registry for MCP servers and A2A agents, in one of two set-ups. The first is asc0.2.12 to asc0.5.23 with an AWS Bedrock AgentCore federation that imported at least one runtime using JWT inbound authentication. The second is asc0.5.3 to asc0.5.23 with ambient Azure credentials available to the registry process. The attacker is a signed-in registry user with EDIT on an imported resource or, for Azure, with the federations-write scope. No deployment, organisation or model is identified.

**Outside boundary:** Neither advisory reports exploitation or a victim, and neither says that the flaw was not used. AgentCore runtimes that use IAM inbound authentication, deployments without ambient Azure credentials, and Azure federations configured with a service principal are described as not affected by the respective token leak. The third route in the first advisory, an address advertised by a runtime's own agent card, needs control of the runtime and not only EDIT. The other Jarvis Registry advisories published the same day (GHSA-3jm5-vwf4-pjwv, GHSA-cxxh-9rrg-vwp2, GHSA-vg93-42jj-v544 and GHSA-8qqg-v359-7gf6) concern different controls and are not assessed here. The fixed release was not independently tested.

## Observation

Jarvis Registry imports MCP servers and agents from AWS Bedrock AgentCore and Azure AI Foundry and signs in to them on behalf of its users. GHSA-j86w-479p-j54h (December 14, 2026, high, CVSS 3.1 8.5) states that for AgentCore runtimes with JWT inbound authentication the registry signs a token with its own key and attaches it to every request, while any user with EDIT could change the stored address and nothing checked that it was still an AgentCore host. EDIT on imported resources is inherited from the federation's access list or granted by a user with SHARE. The receiver could use the token for up to about 65 minutes against any runtime that trusts the registry with the same audience, outside the registry's access control and audit. GHSA-fmgq-mr8w-8j6c (same day, medium, CVSS 3.1 6.3) states that the default user and power-user roles could create an Azure AI Foundry federation, that its endpoint was checked only for presence, and that without a client secret the registry fetched a token from its ambient Azure identity and sent it to that endpoint during a sync. Changing the address of an imported Azure agent had the same effect, and later agent calls also carried the token. Both advisories name asc0.5.24 as fixed; that release is dated December 4, 2026, ten days before the advisories. It limits federation management to administrators, stops edits to imported resources and checks the provider host before a token is attached.

### Observed or reported sequence

1. A signed-in user holds EDIT on an MCP server or agent that the registry imported from AgentCore or Azure AI Foundry or, in the Azure case, creates a new federation, which the default user role allowed.
2. The user sets the stored address or project endpoint to a host they control, and the registry accepts it.
3. The registry attaches its own token to the next request to that address: a tool call, an agent call, an agent-card fetch or, for a new Azure federation, a sync.
4. The user reads the token from the request on their host and, until it expires, can call other AgentCore runtimes or Azure AI Foundry projects as the registry.

### Controls reported as holding

- None observed in a published run. The first advisory states that the registry's own API rejects the AgentCore tokens because it requires a different key identifier, audience and token class.
- The second advisory states that without ambient Azure credentials the token request fails before anything is sent. Neither statement, nor the fix in asc0.5.24, was independently tested.

## Related records

- Related record: [lightdash-ai-agent-repository-read-sends-organization-gitlab-token-to-developer-configured-host-cve-2026-134827](../lightdash-ai-agent-repository-read-sends-organization-gitlab-token-to-developer-configured-host-cve-2026-134827/README.md)
- Related record: [docker-sandboxes-credential-approval-keyed-on-service-name-third-party-kit-key-redirect-cve-2026-136998](../docker-sandboxes-credential-approval-keyed-on-service-name-third-party-kit-key-redirect-cve-2026-136998/README.md)
- Related record: [a2a-java-agentcard-header-name-credential-redirect-cve-2026-111763](../a2a-java-agentcard-header-name-credential-redirect-cve-2026-111763/README.md)
- Related record: [jarvis-registry-agent-proxy-path-traversal-viewer-of-one-agent-acts-as-registry-ghsa-3jm5-vwf4-pjwv](../jarvis-registry-agent-proxy-path-traversal-viewer-of-one-agent-acts-as-registry-ghsa-3jm5-vwf4-pjwv/README.md)
- Related record: [jarvis-registry-agent-proxy-forwards-caller-bearer-token-to-registered-agents-ghsa-vg93-42jj-v544](../jarvis-registry-agent-proxy-forwards-caller-bearer-token-to-registered-agents-ghsa-vg93-42jj-v544/README.md)
- Related record: [jarvis-registry-registered-mcp-server-and-agent-urls-no-destination-check-internal-ssrf-ghsa-cxxh-9rrg-vwp2](../jarvis-registry-registered-mcp-server-and-agent-urls-no-destination-check-internal-ssrf-ghsa-cxxh-9rrg-vwp2/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. Two Jarvis Registry repository advisories published on December 14, 2026, neither with a CVE, describe one missing check: the registry attached its own cloud credential to a request without confirming that the destination was still the provider's host. GHSA-j86w-479p-j54h (high, asc0.2.12 to asc0.5.23) covers MCP servers and A2A agents imported from AWS Bedrock AgentCore: a user with EDIT could change the stored address, and later tool and agent calls sent a token signed by the registry to the new host. GHSA-fmgq-mr8w-8j6c (medium, asc0.5.3 to asc0.5.23) covers Azure AI Foundry: a user allowed to create federations could name their own endpoint, or an editor could change an imported agent's address, and the registry sent its Azure identity token there. The case is in scope because these are credentials that the registry carries on MCP tool calls and agent calls, and a less privileged user could redirect them to a host they were not meant for. One Azure route sends the token during a federation sync and not during an agent call; it is kept here because the token and the missing host check are the same. The binding of the credential to its destination is routed to Cn-5 and the destination boundary to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (Jarvis, AgentCore, managed identity, DefaultAzureCredential); that search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence. The advisories give reproduction steps and the expected result but print no recorded run, and a mechanism described by a maintainer carries no scored anchor under the library's scoring rule.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** No effective control. Nothing checked that a changed address was still an AgentCore host, and the registry attached its signed token whatever the target host. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-j86w-479p-j54h): Details, 'Background' and 'Path 1'
- **Reach:** Account or added item. The attacker is a registry user who holds EDIT access on an imported server or agent. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-j86w-479p-j54h): Proof of concept, 'Prerequisites'; CVSS vector
- **Impact:** Data or action. The attacker's host receives a registry-signed token that AgentCore runtimes trusting the same issuer and audience accept until it expires. [Source](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-j86w-479p-j54h): Summary; Impact, 'Consequence'
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ascending-llc/jarvis-registry repository security advisory GHSA-j86w-479p-j54h — Editing a federated AWS AgentCore resource lets users with EDIT access obtain registry-signed AgentCore runtime tokens (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-j86w-479p-j54h)
- [ascending-llc/jarvis-registry repository security advisory GHSA-fmgq-mr8w-8j6c — Federation endpoint validation allows non-admin users to obtain the registry's Azure managed-identity token (published 2026-12-14)](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-fmgq-mr8w-8j6c)
- [ascending-llc/jarvis-registry release asc0.5.24 (published 2026-12-04)](https://github.com/ascending-llc/jarvis-registry/releases/tag/asc0.5.24)
- [ascending-llc/jarvis-registry source at tag asc0.5.23 — registry_pkgs/oauth/headers.py, AgentCore runtime authentication](https://github.com/ascending-llc/jarvis-registry/blob/asc0.5.23/registry-pkgs/src/registry_pkgs/oauth/headers.py#L82-L101)
- [ascending-llc/jarvis-registry source at tag asc0.5.24 — registry_pkgs/oauth/headers.py, AgentCore runtime authentication](https://github.com/ascending-llc/jarvis-registry/blob/asc0.5.24/registry-pkgs/src/registry_pkgs/oauth/headers.py#L90-L103)
- [ascending-llc/jarvis-registry source at tag asc0.5.23 — registry_pkgs/scopes.yml, role scopes](https://github.com/ascending-llc/jarvis-registry/blob/asc0.5.23/registry-pkgs/src/registry_pkgs/scopes.yml)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
