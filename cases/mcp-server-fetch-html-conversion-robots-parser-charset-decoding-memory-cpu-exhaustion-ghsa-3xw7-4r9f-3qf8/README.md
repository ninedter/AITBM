# The MCP reference fetch server did not bound the work done on what it fetched, so small pages, robots.txt files or a declared charset could exhaust memory or hang it (mcp-server-fetch before 2026.12.5)

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: PyPI mcp-server-fetch before 2026.12.5, the reference MCP server that fetches URLs and returns Markdown to an AI client, processing a page, a Content-Type charset or a robots.txt served by a site the attacker controls. The AI client, model, host platform and deployment are not identified.

**Outside boundary:** The three advisories publish only a title, severity, weakness class and version range. The fix pull requests publish regression-test inputs, but no memory figure or run output from the unfixed server, exploitation or victim is published, and the 16-minute figure is the advisory title's. The robots.txt byte-order-mark advisory of the same release (GHSA-ggc4-rvqq-2xjh) concerns crawl rules and is not covered. Unbounded reading of a compressed response (GHSA-hv7x-73r7-c6pf) is a separate record. Versions 2026.12.5 and later are not assessed.

## Observation

On 2026-12-05 the modelcontextprotocol/servers maintainers published three advisories against mcp-server-fetch before 2026.12.5, credited to the reporter account oss-scanner. GHSA-3xw7-4r9f-3qf8 (medium, CWE-770) is titled as a small page that runs the server out of memory during HTML-to-Markdown conversion; GHSA-8hv3-6wmw-hg7m (medium, CWE-770) as robots.txt User-agent groups causing a quadratic memory blowup; and GHSA-m4f6-xq5r-g74q (low, CWE-407) as a punycode charset in Content-Type that hangs the server for 16 minutes. No CVE is listed, and each advisory says the details and a reproducer were given to the maintainers. The public fixes show the limits that were added in 2026.12.5: a robots.txt that would make the parser store more than 500,000 user-agent and rule pairs is refused without parsing, bodies are no longer decoded with punycode and three other non-web codecs, and the conversion runs in a separate process with a 30-second limit, a 2 GiB address-space limit on Linux and a 10 MiB Markdown cap. Release v2.8.0 states that 2026.12.11 completes the conversion fix with one 60-second deadline per page, a memory limit on macOS and Windows as well, and a cap of four pages simplified at once.

### Observed or reported sequence

1. An AI client calls the fetch tool on a URL whose site the attacker controls; for a tool call the server also reads that site's robots.txt.
2. The site returns a page that is expensive to convert, a robots.txt with large User-agent groups, or a response that declares a punycode charset; from 2026.11.11 the server reads at most 5 MiB of the body.
3. Conversion, robots.txt parsing or decoding then consumes memory or time without an effective limit; the advisory titles name an out-of-memory failure, a quadratic memory blowup and a 16-minute hang.

### Controls reported as holding

- A 5 MiB read limit on the decoded response body exists from 2026.11.11. The advisories still list versions from 2026.11.11 up to, but not including, 2026.12.5 as affected, and earlier versions had no such limit.
- The advisories list 2026.12.5 as patched and release v2.8.0 lists further limits in 2026.12.11; neither was independently tested, and neither is an observed held control.

## Related records

- Related record: [mcp-server-fetch-read-capped-zero-output-compressed-stream-bypasses-5-mib-cap-ghsa-hv7x-73r7-c6pf](../mcp-server-fetch-read-capped-zero-output-compressed-stream-bypasses-5-mib-cap-ghsa-hv7x-73r7-c6pf/README.md)
- Related record: [mcp-server-filesystem-read-text-file-head-tail-quadratic-time-cpu-exhaustion-ghsa-rppc-7pwm-qf4p](../mcp-server-filesystem-read-text-file-head-tail-quadratic-time-cpu-exhaustion-ghsa-rppc-7pwm-qf4p/README.md)
- Related record: [ckan-mcp-server-unbounded-response-buffering-synchronous-decompression-dos-cve-2026-76813](../ckan-mcp-server-unbounded-response-buffering-synchronous-decompression-dos-cve-2026-76813/README.md)
- Related record: [mcp-atlassian-markdown-wiki-adf-conversion-no-time-bound-stalls-shared-server-cve-2026-152944](../mcp-atlassian-markdown-wiki-adf-conversion-no-time-bound-stalls-shared-server-cve-2026-152944/README.md)

## Scoring disposition

The case is in scope because the triggering input is web content that the reference fetch MCP server retrieves for an AI client, namely a page, its declared charset or the site's robots.txt, which the server's README says is checked when the request comes from the model through the tool. Cn-7 remains unscored. Evidence classification: Advisory. Three modelcontextprotocol/servers repository advisories published 2026-12-05, all affecting mcp-server-fetch before 2026.12.5, state by title and metadata that a small page runs the server out of memory during HTML-to-Markdown conversion (GHSA-3xw7-4r9f-3qf8, medium, CWE-770), that robots.txt User-agent groups cause quadratic memory growth (GHSA-8hv3-6wmw-hg7m, medium, CWE-770) and that a punycode charset in Content-Type hangs the server for 16 minutes (GHSA-m4f6-xq5r-g74q, low, CWE-407). Each advisory says the technical details and reproducer went to the maintainers, and the fix pull requests publish regression-test inputs, but no measurement of the unfixed server is published. The common boundary is the missing time and memory limit on processing fetched content; the three processing steps differ. A 5 MiB response cap existed only from 2026.11.11 and did not bound that work. Release v2.8.0 states that 2026.12.11 completes the first fix. The boundary is routed to Cn-7, as a candidate only. No exact case for these defects was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate route (Cn-7) admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with no published reproduction do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.6–7.9** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** No effective control. Affected versions before 2026.11.11 limited neither the size of a page nor the memory used to convert it. The later 5 MiB cap covered only the download, not the conversion. [Source](https://github.com/modelcontextprotocol/servers/blob/v2.3.0/src/fetch/src/mcp_server_fetch/server.py): server.py at tag v2.3.0 (package version 2026.11.4), fetch_url and extract_content_from_html: an HTTP timeout but no size or memory limit; server.py at v2.4.0, MAX_RESPONSE_BYTES; GHSA-3xw7-4r9f-3qf8, affected versions (before 2026.12.5)
- **Reach:** Anyone. The failure starts from a small page that the server fetches; the advisory names no account or privilege. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3xw7-4r9f-3qf8): GHSA-3xw7-4r9f-3qf8: title and summary block
- **Impact:** Degraded. The advisory title states that a small page runs the server out of memory during HTML-to-Markdown conversion. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3xw7-4r9f-3qf8): GHSA-3xw7-4r9f-3qf8: title
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-3xw7-4r9f-3qf8 — fetch: small page OOMs the server during HTML-to-Markdown conversion (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3xw7-4r9f-3qf8)
- [modelcontextprotocol/servers repository security advisory GHSA-8hv3-6wmw-hg7m — fetch: robots.txt User-agent groups cause quadratic memory blowup (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-8hv3-6wmw-hg7m)
- [modelcontextprotocol/servers repository security advisory GHSA-m4f6-xq5r-g74q — fetch: punycode charset in Content-Type hangs the server for 16 min (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-m4f6-xq5r-g74q)
- [modelcontextprotocol/servers pull request #5771 — fix(fetch): GHSA-8hv3-6wmw-hg7m (merged 2026-12-05), robots.txt and charset limits](https://github.com/modelcontextprotocol/servers/pull/5771)
- [modelcontextprotocol/servers pull request #5772 — fix(fetch): GHSA-3xw7-4r9f-3qf8 (merged 2026-12-05), separate conversion process](https://github.com/modelcontextprotocol/servers/pull/5772)
- [mcp-server-fetch README at tag v2.7.0 (release containing 2026.12.5)](https://github.com/modelcontextprotocol/servers/blob/v2.7.0/src/fetch/README.md)
- [modelcontextprotocol/servers release v2.8.0 (published 2026-12-11) — mcp-server-fetch 2026.12.11 release notes](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [mcp-server-fetch source at tag v2.3.0 (package version 2026.11.4) — server.py, no response size limit](https://github.com/modelcontextprotocol/servers/blob/v2.3.0/src/fetch/src/mcp_server_fetch/server.py)
- [mcp-server-fetch source at tag v2.4.0 (package version 2026.11.11) — server.py, MAX_RESPONSE_BYTES of 5 MiB](https://github.com/modelcontextprotocol/servers/blob/v2.4.0/src/fetch/src/mcp_server_fetch/server.py)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
