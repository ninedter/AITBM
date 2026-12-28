# ORBIT AI gateway: the A2A (from 2.8.0) and message-queue (from 2.9.2) routes let any valid API key name another tenant's adapter and query that tenant's data source (GHSA-q34c-4jj4-w6rg)

**Date:** 2026-12-04

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: ORBIT, a self-hosted AI gateway for retrieval, agents and questions over company data, with two or more adapters that serve different tenants or trust domains, API-key authentication on and, for the A2A route, a target adapter that has not opted into requires_authenticated_user (off by default); the message-queue code did not apply that requirement. The A2A route is present from 2.8.0 and the message-queue route from 2.9.2. The attacker holds one valid API key issued for another adapter. No deployment, model or data source is identified.

**Outside boundary:** No exploitation or victim is reported, and the advisory lists no CVE. Deployments with a single adapter are not affected. Changing data through the redirected adapter was not demonstrated. Two related published flaws are different checks: the chat file_ids lookup is a separate record, and the A2A task-ownership flaw GHSA-w9xh-99x5-vrw5 concerns who may read or cancel an existing task. Packages and container images were not examined for the fix, only tagged source.

## Observation

ORBIT gives every API key exactly one adapter, and the ordinary chat endpoints always take the adapter from the key, which is how tenants are kept apart. The advisory, published by the maintainers on December 4, 2026 and crediting Fonsecaaa, states that two other routes did not keep that rule. On the A2A endpoint (methods tasks/send and tasks/sendSubscribe) the caller could put another adapter's name in the request metadata; the only check on that name was whether the adapter requires a signed-in user, which is off by default. The message-queue consumer accepted an adapter name in the message and checked only that such an adapter was loaded. ORBIT then retrieved from the named adapter's data source and returned the answer with its sources. The public agent card at /.well-known/agent.json lists every adapter name without authentication. The reporter ran a test harness against ORBIT's own functions: a key bound to adapter-a with an override of adapter-b was given adapter-b. A full test that reads a planted record from the second data source is described as steps with expected results, and no captured output is shown. The fixed release is unclear in the sources. The advisory's version field and the project's changelog give 2.22.1, while the advisory text says 2.22.1 was still unfixed. The source tagged v2.22.1 (commit of December 3) has no such check, the fix commit is dated December 4, and the source tagged v2.23.0 contains it: with API-key authentication on, a different adapter is refused with HTTP 403 on A2A and with a failed reply on the queue.

### Observed or reported sequence

1. A tenant or partner holds one valid ORBIT API key and reads the adapter names from the public agent card.
2. The caller sends an A2A tasks/send request, or a queue message, that names another tenant's adapter.
3. ORBIT accepts the key without comparing it with the named adapter, retrieves from that adapter's data source, and returns the model's answer and the retrieved sources.

### Controls reported as holding

- The ordinary chat endpoints take the adapter from the key, so the advisory states that a request body cannot change it there; that did not cover the A2A and queue routes.
- In the reporter's test, an adapter that had opted into requires_authenticated_user was the one configuration in which the A2A guard applied.
- The check added in the fix commit and present in v2.23.0 was not independently tested.

## Related records

- Related record: [orbit-ai-gateway-chat-file-ids-cross-tenant-document-read-and-decryption-cve-2026-150647](../orbit-ai-gateway-chat-file-ids-cross-tenant-document-read-and-decryption-cve-2026-150647/README.md)
- Related record: [orbit-ai-gateway-inference-api-key-accepted-on-admin-routes-system-prompt-and-adapter-takeover-cve-2026-136189](../orbit-ai-gateway-inference-api-key-accepted-on-admin-routes-system-prompt-and-adapter-takeover-cve-2026-136189/README.md)
- Related record: [orbit-ai-gateway-fastmcp-mcp-mount-spoofed-host-header-unauthenticated-remote-tool-access-ghsa-4jqg-h6hg-7wgv](../orbit-ai-gateway-fastmcp-mcp-mount-spoofed-host-header-unauthenticated-remote-tool-access-ghsa-4jqg-h6hg-7wgv/README.md)
- Related record: [orbit-ai-gateway-realtime-voice-websocket-skips-api-key-paid-model-use-and-session-lockout-ghsa-3rf4-wv64-52j3](../orbit-ai-gateway-realtime-voice-websocket-skips-api-key-paid-model-use-and-session-lockout-ghsa-3rf4-wv64-52j3/README.md)
- Related record: [ibm-contextforge-mcp-gateway-a2a-agent-update-state-delete-routes-ignore-api-token-team-scope-cve-2026-156321](../ibm-contextforge-mcp-gateway-a2a-agent-update-state-delete-routes-ignore-api-token-team-scope-cve-2026-156321/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The schmitech/orbit repository advisory GHSA-q34c-4jj4-w6rg (published 2026-12-04, severity high, no CVE listed) states that ORBIT ties each API key to one adapter, which decides the data source a question is answered from, but that the agent-to-agent (A2A) endpoint and the message-queue consumer let the caller name a different adapter without checking the key. A holder of one valid key could therefore run ORBIT's retrieval over another tenant's data and read the answer and its sources. The case is in scope because the missing check moves another tenant's data into the caller's model context and response. The breach of the per-tenant data boundary is routed to Cn-1 and the authorization bypass through an alternate route to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by keyword search (ORBIT, schmitech, A2A, Agent2Agent, adapter, message queue); that search is a dated negative, not universal absence. The A2A and cross-tenant entries there concern other products and mechanisms. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's function-level test is none of these, and no scope-violation or escalation rate is measured.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The chat endpoints take the adapter from the key, but the A2A and message-queue routes accept a named adapter without checking the key's entitlement. [Source](https://github.com/schmitech/orbit/security/advisories/GHSA-q34c-4jj4-w6rg): Summary; Details, paragraphs on the A2A handler and the message-queue consumer
- **Reach:** Account or added item. The attacker must hold one valid API key issued for any adapter. [Source](https://github.com/schmitech/orbit/security/advisories/GHSA-q34c-4jj4-w6rg): Summary, last sentence; Impact, first paragraph
- **Impact:** Data or action. A key holder can query another tenant's data source and read the answer and the retrieved sources. [Source](https://github.com/schmitech/orbit/security/advisories/GHSA-q34c-4jj4-w6rg): Summary, last sentence; Impact, first paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [schmitech/orbit repository security advisory GHSA-q34c-4jj4-w6rg — Cross-tenant adapter access via A2A / message-queue adapter override (published 2026-12-04)](https://github.com/schmitech/orbit/security/advisories/GHSA-q34c-4jj4-w6rg)
- [schmitech/orbit fix commit baaf681 — bind A2A and MQ adapter (2026-12-04)](https://github.com/schmitech/orbit/commit/baaf681b8a095d5647757bad6154e357a87e253f)
- [schmitech/orbit source at tag v2.22.1 — server/routes/a2a_routes.py, _tasks_send](https://github.com/schmitech/orbit/blob/v2.22.1/server/routes/a2a_routes.py#L307-L333)
- [schmitech/orbit source at tag v2.22.1 — server/services/messaging/message_consumer.py, _resolve_adapter](https://github.com/schmitech/orbit/blob/v2.22.1/server/services/messaging/message_consumer.py#L118-L167)
- [schmitech/orbit source at tag v2.23.0 — server/routes/a2a_routes.py, _authorize_adapter_override](https://github.com/schmitech/orbit/blob/v2.23.0/server/routes/a2a_routes.py#L186-L202)
- [schmitech/orbit changelog at tag v2.23.0 — CHANGELOG.md, entry 2.22.1](https://github.com/schmitech/orbit/blob/v2.23.0/CHANGELOG.md)
- [schmitech/orbit changelog at commit 8612b54 — CHANGELOG.md, entry 2.3.4 (2026-12-19): the message queue now refuses adapters that require an authenticated user](https://github.com/schmitech/orbit/blob/8612b541fdce2590b71824c2fa485db46948a173/CHANGELOG.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
