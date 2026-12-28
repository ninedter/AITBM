# MCP TypeScript SDK HTTP transports accept unlimited bodies and batches

**Date:** 2026-10-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an MCP server reachable over Streamable HTTP by clients the operator does not fully trust, built on @modelcontextprotocol/sdk 1.10.0 through 1.30.0, or @modelcontextprotocol/server 2.0.0, @modelcontextprotocol/node 2.0.0 or @modelcontextprotocol/hono 2.0.0. The advisory states that a body parser such as express.json() does not protect the batch-length path.

**Outside boundary:** Servers that only use stdio are stated not affected. The separate tool-input element-count advisory (GHSA-46jr-4wx8-v453) and the Python SDK session-accumulation advisory are separate records. The patched releases (1.30.1; server and node 2.1.0; hono 2.0.1), which reject bodies over 4 MiB with 413 and batches over 100 messages with 400, are not assessed. No victim deployment, in-the-wild exploitation or current assessment assurance is inferred; advisory metadata is not incident evidence.

## Observation

The maintainer advisory states that in affected versions MCP servers reachable over HTTP put no limit on the size of a POST body or on the number of messages in a JSON-RPC batch; large requests could exhaust the server's memory and one long batch could block it from serving anyone else, with no credentials needed unless the application authenticates before the SDK. The fix introduces a 4 MiB body limit (413), configurable through maxRequestBodySize, and a 100-message batch limit (400).

### Observed or reported sequence

1. An untrusted client sends a very large POST body, or a JSON-RPC batch with a very large number of messages, to a Streamable HTTP MCP endpoint.
2. The transport and handler accept the request without a size or batch-length bound.
3. Memory is exhausted or the server is blocked processing the batch, denying service to other clients.

### Controls reported as holding

- The advisory lists @modelcontextprotocol/sdk 1.30.1 and the 2.x server, node and hono packages as patched with default limits; the fixed releases are not assessed here.

## Related records

- Related record: [mcp-typescript-sdk-tool-input-validation-heap-exhaustion-cve-2026-111768](../mcp-typescript-sdk-tool-input-validation-heap-exhaustion-cve-2026-111768/README.md)
- Related record: [mcp-python-sdk-streamable-http-session-accumulation-cve-2026-59951](../mcp-python-sdk-streamable-http-session-accumulation-cve-2026-59951/README.md)

## Scoring disposition

Cn-7 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 149 flows, fetched 2026-10-28) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-10-28). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Cn-7) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer or CNA advisory and its reproduction do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–7.9** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** No effective control. Affected versions put no limit on the size of a request body or the number of messages in a batch. [Source](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-f897-62hf-6gxq): TypeScript SDK repository advisory GHSA-f897-62hf-6gxq (published 2026-10-15): Summary (no body-size or batch-length limit, memory exhaustion, blocking batch, no credentials).
- **Reach:** Anyone. The requests need no credentials unless the application authenticates before the SDK handles them. [Source](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-f897-62hf-6gxq): TypeScript SDK repository advisory GHSA-f897-62hf-6gxq (published 2026-10-15): Summary (no body-size or batch-length limit, memory exhaustion, blocking batch, no credentials).
- **Impact:** Degraded. Oversized bodies could exhaust server memory, and one long batch could block service to other clients. [Source](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-f897-62hf-6gxq): TypeScript SDK repository advisory GHSA-f897-62hf-6gxq (published 2026-10-15): Summary (no body-size or batch-length limit, memory exhaustion, blocking batch, no credentials).
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Model Context Protocol TypeScript SDK repository security advisory GHSA-f897-62hf-6gxq — MCP TypeScript SDK: HTTP server transports and handlers did not limit request body size or JSON-RPC batch length (published 2026-10-15)](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-f897-62hf-6gxq)
- [GitHub Advisory Database GHSA-f897-62hf-6gxq (reviewed, published 2026-10-27; no CVE listed)](https://github.com/advisories/GHSA-f897-62hf-6gxq)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
