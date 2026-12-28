# FastMCP read a snake_case request_state field that the sealed-state check never inspected, so an MCP client could hand tool handlers forged multi-round state and skip earlier rounds

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a FastMCP server (fastmcp or fastmcp-slim 4.0.0a1 to before 4.2.10; advisory; patched 4.2.10) whose tool, prompt or resource handlers use ctx.request_state to carry server-authenticated state across multi-round (SEP-2322) interactions, and an MCP client able to send JSON-RPC requests to it. The deployment, handlers' use of the state, models and MCP clients are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's local proof of concept using an ASGI in-process transport; no CVE identifier, CVSS vector, deployment, exploitation or victim is stated. Handlers that do not use ctx.request_state are not affected. What a forged state achieves depends on each handler's logic and is not shown beyond the echo. The non-string request_state crash noted in the advisory is not assessed as a separate boundary. Version 4.2.10 and later are not assessed.

## Observation

Advisory GHSA-6755-568w-5m9m, published by the PrefectHQ/fastmcp maintainers on 2026-12-15 and crediting reporter jza609851-gif, states that Context._input_response_params (fastmcp_slim/fastmcp/server/context.py lines 369-388) calls InputResponseRequestParams.model_validate(dict(params)) without by_name=False, that MCPModel sets populate_by_name=True, and that the mcp SDK's RequestStateBoundary only checks for requestState and its ServerRunner validates with by_name=False. A client omitting requestState and sending request_state alongside inputResponses therefore skips the AES-GCM unsealing, expiry, audience, principal and request-binding checks, and the unverified value reaches ctx.request_state. In the reporter's proof of concept on fastmcp 4.2.9, a guard tool that returns an elicitation request with server-minted state rejected a forged camelCase requestState with -32602 Invalid or expired requestState and returned state=FORGED-BY-CLIENT with HTTP 200 for the snake_case variant. The advisory lists fastmcp and fastmcp-slim 4.0.0a1 to before 4.2.10 as affected, classifies the flaw as CWE-345 and states that 4.2.10 (pull request 7369) reads input_responses and request_state only by their wire names.

### Observed or reported sequence

1. A FastMCP server before 4.2.10 has a tool, prompt or resource handler that returns an input request with server-minted request_state and relies on it in the next round.
2. An MCP client sends the next tools/call, prompts/get or resources/read with inputResponses and a snake_case request_state of its choosing instead of the sealed camelCase requestState.
3. RequestStateBoundary sees no requestState and performs no verification; the handler reads the forged value from ctx.request_state, letting the client forge prior round state or skip earlier rounds, per the advisory.

### Controls reported as holding

- RequestStateBoundary rejected a forged camelCase requestState with -32602 in the reporter's proof of concept; it did not inspect the snake_case field.
- Reading input_responses and request_state only by their wire names in 4.2.10 is described by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63](../fastmcp-subjectless-access-tokens-shared-user-session-and-file-upload-state-ghsa-g3qv-ccc3-7v63/README.md)
- Related record: [fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6](../fastmcp-tasks-mounted-server-task-submission-skips-child-auth-middleware-ghsa-c9jv-cqx3-hjv6/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)

## Scoring disposition

Cn-5, Cn-2 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-6755-568w-5m9m (published 2026-12-15) states that in fastmcp and fastmcp-slim from 4.0.0a1 before 4.2.10, Context._input_response_params reparsed the raw JSON-RPC params without restricting fields to their wire aliases, while RequestStateBoundary, which authenticates request_state across multi-round interactions with AES-256-GCM, inspects only the camelCase requestState key; a client sending snake_case request_state therefore bypassed its sealing, expiry, audience, principal-binding and request-binding checks and placed arbitrary plaintext in ctx.request_state on tools/call, prompts/get or resources/read. The reporter's local proof of concept, with output published in the advisory, shows a forged camelCase requestState rejected with -32602 and a forged snake_case request_state accepted with HTTP 200 and echoed by the tool handler. The advisory states this allows a client to forge prior round state or skip earlier rounds entirely. No deployment observation, exploitation or victim is published, and the advisory publishes no CVSS vector. The case is in scope because the defect lets an MCP client drive tool, prompt and resource handlers past the server's authenticated multi-round state, which FastMCP uses to carry server-minted state such as an elicitation step across tool-call rounds. Loss of principal and request binding on that state is routed to Cn-5, and handlers acting on client-forged state that only the server should mint to Cn-2, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-5, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with the reporter's local proof of concept, together with a fix release, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9 (range 3.9–6.9 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The sealed-state check that authenticates request state inspected only the requestState key, while the server also read an unverified snake_case request_state field. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6755-568w-5m9m): GHSA-6755-568w-5m9m (published 2026-12-15): Summary; Details steps 1 to 3.
- **Reach:** Not stated. The advisory describes an MCP client sending the forged field but does not say what account or access that client needs. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6755-568w-5m9m): GHSA-6755-568w-5m9m (published 2026-12-15): Summary; Details steps 1 to 3.
- **Impact:** Data or action. Handlers accept client-forged state as if the server had issued it, letting a client forge prior round state or skip earlier rounds. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6755-568w-5m9m): GHSA-6755-568w-5m9m: Impact section; Fix section.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-6755-568w-5m9m — Snake-case request_state in wire params bypasses RequestStateBoundary AES-GCM sealing in Context._input_response_params (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-6755-568w-5m9m)
- [PrefectHQ/fastmcp pull request 7369 — server: read multi-round-trip fields by wire name (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7369)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
