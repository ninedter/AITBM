# The MCP reference fetch server counted only decoded bytes against its 5 MiB response limit, so a compressed response that decoded to nothing was read without bound

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: PyPI mcp-server-fetch through 2026.12.5 (audited at commit e849e7cd), the reference MCP server that fetches URLs for an AI client, receiving a chunked response without Content-Length whose gzip or deflate encoding decodes to zero bytes, on a page fetch or a robots.txt check. The AI client, model, destination and deployment are not identified.

**Outside boundary:** The advisory's proof of concept is an offline unit test with a scaled-down 16 KiB limit; no network fetch, server run, measured bandwidth, CPU or stall time, exploitation or victim is published. Who chooses the fetched URL is not stated. The page-simplification limits completed in the same release (GHSA-3xw7-4r9f-3qf8) and the server's SSRF guard are separate boundaries. Version 2026.12.11 is not assessed here.

## Observation

The modelcontextprotocol/servers repository advisory GHSA-hv7x-73r7-c6pf (published 2026-12-11, severity Low, CWE-400 and CWE-770, reporter haotian-deng, affected \<= 2026.12.5, patched 2026.12.11) states that read_capped in src/fetch/src/mcp_server_fetch/server.py checks only the decompressed body length and the inflater's end-of-stream flag, never the raw bytes read from response.aiter_raw(). A chunked response bypasses the Content-Length pre-check, and a gzip header with FCOMMENT or FNAME followed by non-NUL bytes, or a zlib header followed by repeated non-final empty stored blocks, decodes to zero bytes while end-of-stream stays false; because httpx applies per-read rather than total-body timeouts, the loop keeps reading on page fetches and robots.txt checks. The advisory states any remote HTTP server the tool fetches, including during robots.txt checks and redirect hops, can drive unbounded bandwidth and CPU use and indefinite worker blocking. Its offline proof of concept loads the unmodified function from the source and shows it returning an empty, untruncated body after reading 256 KiB of such chunks against a 16 KiB limit, while a patched variant truncates. Release v2.8.0 states that 2026.12.11 now limits the encoded bytes read to 64 KiB past the limit. No CVE is assigned.

### Observed or reported sequence

1. The fetch tool requests a URL, for a page or its robots.txt check, from a server that answers with a chunked response and no Content-Length.
2. The body is gzip with an FCOMMENT or FNAME field of non-NUL bytes, or deflate made of repeated empty stored blocks, so decoding yields zero bytes and never reaches end-of-stream.
3. read_capped keeps reading because only decoded bytes count against the 5 MiB limit and each chunk resets the per-read timeout, so bandwidth, CPU and the worker stay consumed for as long as the server sends.

### Controls reported as holding

- The advisory states that BoundedInflater caps output per decompression step, so the expansion (zip-bomb) case stayed bounded; it did not bound encoded input that produced no output.
- Release v2.8.0 lists 2026.12.11 as the fix; it was not independently tested and is not an observed held control.

## Related records

- Related record: [mcp-server-fetch-ssrf-guard-ipv6-site-local-fec0-classified-public-cve-2026-134492](../mcp-server-fetch-ssrf-guard-ipv6-site-local-fec0-classified-public-cve-2026-134492/README.md)
- Related record: [ckan-mcp-server-unbounded-response-buffering-synchronous-decompression-dos-cve-2026-76813](../ckan-mcp-server-unbounded-response-buffering-synchronous-decompression-dos-cve-2026-76813/README.md)
- Related record: [markdownify-mcp-url-tools-unbounded-fetch-body-no-timeout-resource-exhaustion-cve-2026-145358](../markdownify-mcp-url-tools-unbounded-fetch-body-no-timeout-resource-exhaustion-cve-2026-145358/README.md)

## Scoring disposition

The case is in scope because the triggering input is the HTTP response body that the reference fetch MCP server reads from a destination it fetches for its AI client, including robots.txt checks and redirect hops; the advisory does not state whether a model or prompt-injected agent chose the URL. Cn-7 remains unscored. Evidence classification: Advisory. The modelcontextprotocol/servers repository advisory GHSA-hv7x-73r7-c6pf (published 2026-12-11, severity Low, CWE-400 and CWE-770, reporter haotian-deng) states that in mcp-server-fetch through 2026.12.5 read_capped enforces the documented 5 MiB response limit only against decompressed output bytes, so a chunked response without Content-Length whose gzip or deflate encoding decodes to zero bytes is read without bound, driving unbounded bandwidth and CPU use and indefinite worker blocking. The reporter's offline proof of concept loads the unmodified function from the source and shows it reading 256 KiB of zero-output gzip and deflate chunks against a 16 KiB limit without truncating; no network run, deployment observation, exploitation or victim is published. Release v2.8.0 lists 2026.12.11 as the fix and bounds encoded bytes to 64 KiB past the limit. The missing bound on encoded bytes read is routed to Cn-7, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (briefs-index.js, 195 briefs, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-13) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate route (Cn-7) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory and its reporter's offline unit test do not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.0–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** Control beaten. A response size limit runs on this path but counts only decoded bytes, so a crafted compressed stream that decodes to nothing passes it. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-hv7x-73r7-c6pf): GHSA-hv7x-73r7-c6pf (published 2026-12-11): Summary, both paragraphs; Details, Root Cause.
- **Reach:** Anyone. Any remote web server that the tool fetches, including during robots.txt checks and redirects, can send the crafted response. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-hv7x-73r7-c6pf): GHSA-hv7x-73r7-c6pf: Impact section.
- **Impact:** Degraded. The advisory states unbounded bandwidth and processor use and stalled workers; its offline test shows reading continue past a scaled-down limit. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-hv7x-73r7-c6pf): GHSA-hv7x-73r7-c6pf: Impact section.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-hv7x-73r7-c6pf — mcp-server-fetch read_capped bypasses 5 MiB cap on zero-output streams (published 2026-12-11)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-hv7x-73r7-c6pf)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-fetch 2026.12.11 release notes](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
