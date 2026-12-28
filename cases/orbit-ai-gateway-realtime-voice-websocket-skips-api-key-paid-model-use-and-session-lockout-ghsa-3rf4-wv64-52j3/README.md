# ORBIT's real-time voice WebSocket skipped API-key checks when the adapter was named in the URL, letting anonymous callers open paid OpenAI Realtime or Gemini Live sessions and write into another tenant's chat session, locking its owner out

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: schmitech ORBIT up to 2.23.0 (advisory; patched 2.23.2) with a real-time voice adapter enabled, such as the shipped open-ai-real-time-voice-chat, gemini-live-voice-chat or open-ai-real-time-translation adapters left at requires_api_key_validation false, upstream OpenAI Realtime or Gemini Live credentials held by the server, optional RAG grounding adapters, and a caller able to open the /ws/voice/{adapter_name} WebSocket; for the session lockout the caller also supplies another tenant's session_id. The deployment, upstream accounts, grounding data and models are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's source analysis and a proof-of-concept script without output, a fix commit with its changelog entry, and a later CVE record (CVE-2026-152635); no run output, deployment, exploitation, cost figure or victim is stated. How an attacker learns another tenant's session_id is not described and is outside this boundary. The admin-route API-key, file_ids retrieval, /mcp Host-header and operator-role flaws are separate records. ORBIT 2.23.2 and later are not assessed.

## Observation

Advisory GHSA-3rf4-wv64-52j3, published by the schmitech/orbit maintainers on 2026-12-12 and crediting reporter Vortexx9, states that in ORBIT up to 2.23.0 the WebSocket /ws/voice/{adapter_name}, which bridges to OpenAI's Realtime API or Google Gemini Live plus internal RAG grounding adapters, does not enforce API-key authentication when the adapter is named in the path and api_key is omitted: _resolve_voice_adapter_from_api_key (server/routes/voice_routes.py lines 131-135) returns the requested adapter without consulting the API-key service, and _handle_voice_websocket (lines 243-253) checks only for a non-empty key, behind a TODO, when the adapter's requires_api_key_validation flag is set, which the three shipped real-time voice adapters leave false (config/adapters/audio.yaml). GET /voice/status (lines 407-500) returns active voice adapter names and configurations without authentication. The handler never calls authorize_session_access, so BaseRealtimeWebSocketHandler._persist_turn() writes turns with no API key, ChatHistoryService.add_message() skips its ownership check, and rows with a null api_key_hash are appended to the supplied session_id; because _api_key_owns_session() requires every message to match the caller's key, the legitimate owner then receives 403 on /v1/chat, /api/threads and /api/feedback for that session. The advisory states the impact as unauthenticated consumption of the server's paid OpenAI Realtime or Gemini Live quota and invocation of grounding RAG tools, and injection of messages into any tenant's session that permanently locks its owner out. It lists affected \<= 2.23.0 and patched 2.23.2, classifies the flaw as CWE-306 and publishes CVSS 3.1 9.1. Maintainer commit 0bee4e5 (2026-12-12), tagged v2.23.2, validates the API key on every voice connection except where api_keys.enabled is false or allow_default is set, authorizes the session_id for that key before any turn is read or persisted, and requires a valid key for GET /voice/status.

### Observed or reported sequence

1. An unauthenticated caller lists the configured voice adapters through GET /voice/status, which requires no authentication, per the advisory.
2. The caller opens /ws/voice/{adapter_name} without an api_key; with the adapter named in the path the handler skips API-key resolution and opens the upstream real-time model session, which can invoke RAG grounding adapters.
3. If the caller adds another tenant's session_id, turns are persisted into that session without a key, and the owner's later requests for the session are refused with 403.

### Controls reported as holding

- Where no adapter is named in the path, the resolver refused a keyless request with 401, per the advisory's code excerpt; naming the adapter bypassed it.
- Commit 0bee4e5 (tagged v2.23.2) requires a valid key and session ownership on the voice WebSocket, except for keyless access where api_keys.enabled is false or allow_default is set; it was not independently tested and is not an observed held control.

## Related records

- Related record: [orbit-ai-gateway-inference-api-key-accepted-on-admin-routes-system-prompt-and-adapter-takeover-cve-2026-136189](../orbit-ai-gateway-inference-api-key-accepted-on-admin-routes-system-prompt-and-adapter-takeover-cve-2026-136189/README.md)
- Related record: [orbit-ai-gateway-chat-file-ids-cross-tenant-document-read-and-decryption-cve-2026-150647](../orbit-ai-gateway-chat-file-ids-cross-tenant-document-read-and-decryption-cve-2026-150647/README.md)
- Related record: [orbit-ai-gateway-fastmcp-mcp-mount-spoofed-host-header-unauthenticated-remote-tool-access-ghsa-4jqg-h6hg-7wgv](../orbit-ai-gateway-fastmcp-mcp-mount-spoofed-host-header-unauthenticated-remote-tool-access-ghsa-4jqg-h6hg-7wgv/README.md)
- Related record: [orbit-ai-gateway-operator-role-stdio-mcp-server-and-adapter-class-import-host-code-execution-ghsa-w4cx-pc8q-3cf3](../orbit-ai-gateway-operator-role-stdio-mcp-server-and-adapter-class-import-host-code-execution-ghsa-w4cx-pc8q-3cf3/README.md)

## Scoring disposition

Cn-5, Cn-7 and Cn-1 remain unscored. Evidence classification: Advisory. The schmitech/orbit maintainers' repository advisory GHSA-3rf4-wv64-52j3 (published 2026-12-12) states that in ORBIT up to 2.23.0 the real-time voice WebSocket /ws/voice/{adapter_name}, which bridges to OpenAI's Realtime API or Google Gemini Live and to internal RAG grounding adapters, returns the requested adapter without consulting the API-key service when the adapter is named in the path and no api_key is given; that the three shipped real-time voice adapters default to requires_api_key_validation false and that, when it is true, a TODO accepts any non-empty key; that GET /voice/status lists configured voice adapters without authentication; and that the handler never authorizes the supplied session_id, so keyless turns are appended to another tenant's session and, because the ownership check requires every message in a session to match the caller's key, the owner is then refused with 403. The advisory gives a proof-of-concept script whose results appear only as comments; no run output, deployment observation, exploitation or victim is published. CVE-2026-152635 (CNA VulnCheck) was published on 2026-12-15 and scores the flaw CVSS 3.1 7.3 and CVSS 4.0 6.9, below the advisory's 9.1. The case is in scope because the endpoint invokes model execution and RAG grounding tools for an unauthenticated caller, and it writes conversation turns into another tenant's chat session. Unauthenticated access to model sessions is routed to Cn-5, consumption of the server's paid real-time model quota without an identity-bound limit to Cn-7, and writes into another tenant's session to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-13); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-5, Cn-7, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a proof of concept without published output and a fix commit do not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. ORBIT has an API-key service, but the voice WebSocket returned the requested adapter without consulting it when the adapter was named in the path. [Source](https://github.com/schmitech/orbit/security/advisories/GHSA-3rf4-wv64-52j3): GHSA-3rf4-wv64-52j3 (published 2026-12-12): Details item 2.
- **Reach:** Anyone. The advisory says remote attackers without any key can open the voice endpoint. [Source](https://github.com/schmitech/orbit/security/advisories/GHSA-3rf4-wv64-52j3): GHSA-3rf4-wv64-52j3: Impact section, item 1.
- **Impact:** Data or action. Keyless callers could use the paid voice model and retrieval tools, and could write turns into another tenant's session, which locked out its owner. [Source](https://github.com/schmitech/orbit/security/advisories/GHSA-3rf4-wv64-52j3): GHSA-3rf4-wv64-52j3: Summary, both paragraphs; Details item 3; Impact items 1 and 2
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [schmitech/orbit repository security advisory GHSA-3rf4-wv64-52j3 — Authentication Bypass on Real-Time Voice WebSockets (/ws/voice/{adapter_name}) Leading to Paid Upstream API Abuse and Cross-Tenant Session Lockout (published 2026-12-12)](https://github.com/schmitech/orbit/security/advisories/GHSA-3rf4-wv64-52j3)
- [schmitech/orbit commit 0bee4e5834f8c3086d347c6b62ba11b37d164c7e — GHSA-3rf4-wv64-52j3 require API key on /ws/voice (2026-12-12)](https://github.com/schmitech/orbit/commit/0bee4e5834f8c3086d347c6b62ba11b37d164c7e)
- [schmitech/orbit tag v2.23.2 (2026-12-12)](https://github.com/schmitech/orbit/releases/tag/v2.23.2)
- [CVE-2026-152635 record (CNA VulnCheck, published 2026-12-15)](https://cveawg.mitre.org/api/cve/CVE-2026-152635)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
