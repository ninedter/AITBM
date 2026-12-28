# rmcp Streamable HTTP clients buffer MCP server response bodies without a size limit, enabling memory-exhaustion DoS

**Date:** 2026-11-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the built-in Streamable HTTP clients in the official Rust MCP SDK rmcp 0.2.0 up to but not including 3.9.0 (the reqwest client, transport-streamable-http-client-reqwest, whose JSON path is affected since 0.2.0 and non-2xx path since 1.0.0, and the Unix socket client, transport-streamable-http-client-unix-socket, affected since 1.3.0), which read non-streaming HTTP response bodies into memory with no size limit when a client connects to an MCP server.

**Outside boundary:** The server-sent event path (capped by max_sse_event_size) and custom StreamableHttpClient implementations that enforce their own limits, and the patched release 3.9.0, are outside the assessed path. Three related October rmcp advisories are recorded only as context here and not as separate records: the unbounded tool-schema cache (GHSA-4432-vg92-fqh6 / RUSTSEC-2026-0461, repository advisory 2026-10-20) and the OAuth resource_metadata and authorization-server SSRF filters (GHSA-c9xm-49cp-xcr9, 2026-10-02; GHSA-5p52-q7pq-9fq2 / RUSTSEC-2026-0457, 2026-10-22), whose repository advisories were published earlier in October 2026.

## Observation

The rmcp maintainers' repository advisory states that, before 3.9.0, both built-in Streamable HTTP clients in the official Rust MCP SDK (the reqwest client and the Unix socket client) read non-streaming HTTP response bodies into memory with no size limit, for application/json POST responses and for non-2xx error bodies. A malicious or compromised MCP server can answer with a body that never ends, such as a chunked JSON response streaming whitespace, so the client buffers until it is OOM-killed; the advisory states this works during initialize, before any authentication, and terminates the whole host application on desktop or agent hosts. The maintainers report a local proof of concept of unbounded RSS growth and an independent reproduction, no confidentiality or integrity impact, and a fix in 3.9.0 that bounds successful JSON bodies to 16 MiB and non-success bodies to 64 KiB. RUSTSEC-2026-0462 (issued 2026-11-09) carries the same advisory and CVSS; discovery is credited to kalman5 and independently to jlockwood10.

### Observed or reported sequence

1. A Rust MCP client built on rmcp's built-in Streamable HTTP client connects to an attacker-controlled or compromised MCP server, for example during initialize.
2. The server answers an application/json POST, or a non-2xx request, with a body that never ends, such as a chunked response that streams whitespace indefinitely.
3. The client reads the whole body into memory with no size limit, so its memory grows without bound until the process is OOM-killed; the advisory reports this works during initialize, before any authentication.

### Controls reported as holding

- The advisory lists 3.9.0 as the fixed release, which bounds successful JSON bodies to 16 MiB and non-success bodies to 64 KiB and rejects an oversized Content-Length before reading; the patched release and the workaround of connecting only to trusted servers are not assessed here.

## Related records

- Related record: [envoy-ai-gateway-mcp-session-resume-subject-check-ghsa-953h-535j-jg2v](../envoy-ai-gateway-mcp-session-resume-subject-check-ghsa-953h-535j-jg2v/README.md)
- Related record: [litellm-mcp-gateway-auth-bypass-command-injection](../litellm-mcp-gateway-auth-bypass-command-injection/README.md)

## Scoring disposition

Cn-7 remains unscored. Evidence classification: Advisory. The rmcp maintainers' repository advisory and RUSTSEC-2026-0462 describe the unbounded-buffering defect and its fix but report no BEC, RBVR, LTFR or GDSR measurement for a deployed client, no victim deployment, and only proof-of-concept observations of RSS growth (one local, one independent). No exact case for this variant was found in the AIDEFEND SecureFlow catalog (en/secureflow/flows/catalog.json, 154 flows, fetched 2026-11-10) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-11-10). The Cn-7 route admits only assessment_of_record, incident and secureflow/atlas evidence; an advisory and its proof of concept do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **1.6–4.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** Skipped or mostly failed. The clients read ordinary response bodies into memory with no size limit, although the event-stream path in the same library has a cap. [Source](https://github.com/modelcontextprotocol/rust-sdk/security/advisories/GHSA-c9f9-cp8h-jcj5): rmcp (modelcontextprotocol/rust-sdk) repository security advisory GHSA-c9f9-cp8h-jcj5 (published 2026-11-05): Summary, Details
- **Reach:** Account or added item. The victim's client must connect to an MCP server that the attacker controls or has compromised. [Source](https://github.com/modelcontextprotocol/rust-sdk/security/advisories/GHSA-c9f9-cp8h-jcj5): rmcp (modelcontextprotocol/rust-sdk) repository security advisory GHSA-c9f9-cp8h-jcj5 (published 2026-11-05): Summary, Details
- **Impact:** Degraded. A local proof of concept showed memory growing without limit, and the advisory says the host application is then killed. [Source](https://github.com/modelcontextprotocol/rust-sdk/security/advisories/GHSA-c9f9-cp8h-jcj5): rmcp (modelcontextprotocol/rust-sdk) repository security advisory GHSA-c9f9-cp8h-jcj5 (published 2026-11-05): Proof of concept, Impact
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [rmcp (modelcontextprotocol/rust-sdk) repository security advisory GHSA-c9f9-cp8h-jcj5 — Unbounded response-body buffering in Streamable HTTP clients (published 2026-11-05)](https://github.com/modelcontextprotocol/rust-sdk/security/advisories/GHSA-c9f9-cp8h-jcj5)
- [RUSTSEC-2026-0462 — rmcp: Unbounded response body buffering in Streamable HTTP clients (reported 2026-11-05, issued 2026-11-09)](https://rustsec.org/advisories/RUSTSEC-2026-0462.html)
- [rmcp 3.9.0 release (fixed release)](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.9.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
