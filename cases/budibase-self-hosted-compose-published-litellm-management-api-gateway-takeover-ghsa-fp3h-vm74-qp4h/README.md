# Budibase's self-hosting compose file published the internal LiteLLM gateway's management API on every network interface; an operator reports that outsiders created administrator accounts on it and held control for about 3.5 months

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted Budibase instance started from the official hosting/docker-compose.yaml, version 3.30.0 or later before the fix, whose internal LiteLLM gateway (litellm:1.80.15-stable.1 in the affected instance) was published on port 4000 of every interface with a randomly generated master key, on a host the operator describes as firewalled. The operator is not named, the Budibase version it ran is not stated, and the operator says the instance had no legitimate users.

**Outside boundary:** The flaws in LiteLLM itself are upstream defects with their own records and are not assessed here: the advisory names CVE-2026-42271 (command execution through MCP test endpoints) and CVE-2026-49468, and does not identify which flaw the first requests used. Command execution in the container is not established. The single-container Budibase image, which also declares port 4000, the shipped default master key, and Budibase Cloud are not assessed. No other affected operator is identified. The two outside addresses are not attributed to any actor.

## Observation

The Budibase/budibase repository security advisory GHSA-fp3h-vm74-qp4h (published 2026-12-08, severity high, CWE-1327), titled as confirmed exploited in the wild, reports that hosting/docker-compose.yaml publishes the internal-only LiteLLM service on 0.0.0.0:4000 although Budibase's own services reach it over the internal Docker network. Docker's port publishing is evaluated before the host's input filter, so a firewall rule denying the port does not block it. The reporting operator states that its self-hosted instance, which used a randomly generated master key, was compromised about one month after the container started and that the attacker held administrative control of the LiteLLM proxy for roughly 3.5 months. Its container log shows one outside address changing the gateway's default user settings so that new users became proxy administrators, and creating a user; a second address repeated the sequence hours later and also registered an MCP server, called a tool endpoint and deleted the registration. Afterwards the operator counts 50,374 proxied requests, 146 virtual keys and seven attacker-created accounts, two of them proxy administrators. The log also shows 159 successful calls through the same open port to MCP test endpoints that can start a process in that LiteLLM version; the operator attributes these calls to scanning infrastructure and says it cannot prove that commands ran. The attacker also registered custom model endpoints, and retry traffic against them exhausted the host's memory and took the Budibase stack down for two hours, which is how the operator noticed. The advisory lists 3.30.0 and later as affected and 4.3.0 as fixed; a commit of November 16, 2026 removed the port mapping, and the compose file tagged v4.2.0 no longer contains it.

### Observed or reported sequence

1. An operator starts Budibase from the official compose file, which publishes the internal LiteLLM gateway on port 4000 of every interface; a host firewall rule that denies the port does not take effect.
2. An outside address reaches the management API, changes the default user settings so that new users are proxy administrators, and creates a user; a second address repeats this and briefly registers an MCP server.
3. The attacker uses the new administrator accounts to create virtual keys and further accounts and to proxy tens of thousands of requests, and registers custom model endpoints. Calls that the operator attributes to scanning infrastructure reach the MCP test endpoints through the same open port.
4. Retry traffic against those endpoints exhausts the host's memory and stops the Budibase stack for two hours, which leads the operator to discover the compromise.

### Controls reported as holding

- Part of the gateway's authorization held: the operator's log shows the first address's attempt to register an MCP server refused with 403, and 427 unauthenticated requests to the MCP test endpoints rejected with 401.
- The operator states that container isolation limited the damage: the container was not privileged, had no added capabilities or Docker socket, and its one bind-mounted file was untouched.
- The random master key and the host firewall were in place but did not prevent the takeover. Removal of the port mapping is a later fix, not a control present in the event.

## Related records

- Related record: [litellm-mcp-gateway-auth-bypass-command-injection](../litellm-mcp-gateway-auth-bypass-command-injection/README.md)
- Related record: [litellm-control-plane-active-exploitation](../litellm-control-plane-active-exploitation/README.md)
- Related record: [mcp-memory-service-docker-compose-documented-default-api-key-memory-store-access-cve-2026-157278](../mcp-memory-service-docker-compose-documented-default-api-key-memory-store-access-cve-2026-157278/README.md)

## Scoring disposition

Cn-1, Cn-2, Cn-5 and Cn-7 remain unscored. Evidence classification: Confirmed incident. In the Budibase/budibase repository advisory GHSA-fp3h-vm74-qp4h (published 2026-12-08, severity high, no CVE listed), the operator of a self-hosted instance states that it was compromised because the official compose file publishes the internal-only LiteLLM service on 0.0.0.0:4000, which Docker's port rules keep reachable even when the host firewall denies the port. From its preserved container log the operator reports that two outside addresses changed the gateway's default user settings and created proxy administrators, and that the accounts created this way were used for 50,374 proxied requests and 146 virtual keys over roughly 3.5 months. The case is in scope because AI infrastructure was exploited, and because the exposed interface controls model access, virtual keys and MCP servers. Publishing an internal service beyond its intended network scope is routed to Cn-1, self-created administrator accounts to Cn-2, acceptance of the callers' identity to Cn-5 and the memory exhaustion that ended the event to Cn-7, as candidates only. The operator's account can supply the incident evidence class these sub-metrics admit, but no complete anchor is established: the log records no headers, so the operator cannot prove that the first requests carried no credential; the same gateway refused one request on the first connection with 403 and 427 unauthenticated MCP test requests with 401, so an absence of all identity or escalation controls is not shown; the flaw used is not identified; and no gateway limits on retries or memory are described. No exact case for this deployment was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; existing entries concern other LiteLLM defects, not Budibase's published port; that search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** Skipped or mostly failed. The compose file kept other internal services such as the database and Redis unpublished but opened the internal LiteLLM management port on every network interface. [Source](https://github.com/Budibase/budibase/security/advisories/GHSA-fp3h-vm74-qp4h): What we ruled out first, table of published services and the paragraph after it
- **Reach:** Anyone. Outside addresses with no earlier log entries reached the exposed port and succeeded at once; the operator describes the first break-in as unauthenticated. [Source](https://github.com/Budibase/budibase/security/advisories/GHSA-fp3h-vm74-qp4h): Details, section 1, 'Confirmed exploitation'
- **Impact:** Full control. Attackers created administrator accounts and held administrative control of the operator's LiteLLM proxy for about three and a half months. [Source](https://github.com/Budibase/budibase/security/advisories/GHSA-fp3h-vm74-qp4h): Summary, last paragraph; Details, section 1
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report (operator's account, published by the maintainers) — Budibase/budibase repository security advisory GHSA-fp3h-vm74-qp4h, Official self-host docker-compose publishes the internal LiteLLM management API on 0.0.0.0:4000 (published 2026-12-08)](https://github.com/Budibase/budibase/security/advisories/GHSA-fp3h-vm74-qp4h)
- [Budibase/budibase commit e4ad17c — Remove port binding for litellm-service in docker-compose files (2026-11-16)](https://github.com/Budibase/budibase/commit/e4ad17c7128a803c3272711d58b45ff1dddcc454)
- [Budibase/budibase hosting/docker-compose.yaml at tag 3.30.0 (released 2026-02-18; LiteLLM port mapping present)](https://github.com/Budibase/budibase/blob/3.30.0/hosting/docker-compose.yaml)
- [Budibase/budibase hosting/docker-compose.yaml at tag v4.2.0 (released 2026-11-30; LiteLLM port mapping absent)](https://github.com/Budibase/budibase/blob/v4.2.0/hosting/docker-compose.yaml)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
