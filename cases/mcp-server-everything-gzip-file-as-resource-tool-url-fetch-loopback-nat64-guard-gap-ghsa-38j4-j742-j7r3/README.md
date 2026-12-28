# The MCP reference everything server's gzip-file-as-resource tool fetched any URL given in a tool call, loopback addresses included, before 2.1.0, and the address guard added then still treated NAT64 addresses as public before 2.3.1 (GHSA-38j4-j742-j7r3)

**Date:** 2026-09-04

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: npm @modelcontextprotocol/server-everything with the gzip-file-as-resource tool in its default settings. The unguarded state covers 2026.1.14, the first version in the advisory's date-based range, to 2026.8.31, and 1.0.0 to 2.0.1; the NAT64 gap covers 2.1.0 to before 2.3.1 and matters only on a network with a NAT64 or DNS64 path to internal addresses. The caller is any MCP client, or a model acting through one, that sets the tool's URL argument. The project describes the package as a test server for builders of MCP clients. No deployment or model is identified.

**Outside boundary:** No exploitation or victim is reported. The same finder's report on mcp-server-fetch, posted in the same comment, concerns a different server and is not assessed here. CVE-2026-104120, assigned by VulDB, names both packages as affected, but the function and file it describes (fetch_url in mcp_server_fetch/server.py) belong to mcp-server-fetch, and the npm registry lists no everything server release with the version numbers it gives (2026.6.0 to 2026.6.4), so its scores are not shown for this tool. The guard's check-then-fetch design, which the maintainers document as open to DNS rebinding, is a stated limitation rather than part of this record. The fixes were not independently tested.

## Observation

The everything server's gzip-file-as-resource tool downloads the URL in its data argument and returns the content as a compressed resource. In a report posted on 2026-09-04, a finder stated that the tool's only host restriction, the GZIP_ALLOWED_DOMAINS list, was empty by default and that an empty list allowed every domain, with no check for loopback, private or link-local addresses. In the finder's run on version 2026.1.26 over MCP stdio, a tool call with a loopback URL returned the body of a local test service. On 2026-10-18 another user reproduced this at commit bbb701e, where the package version is 1.0.0: a loopback URL returned the test content, a request to the link-local metadata address was attempted and timed out instead of being refused, and with the allow-list set to localhost a redirect from that name to 127.0.0.1 was still followed. The maintainers' pull request 5295, merged on 2026-10-27 and released in version 2.1.0 on 2026-10-28, makes the tool resolve the host and refuse non-public addresses before every request and redirect, unless an opt-in is set. The pull request states that the NAT64 prefix 64:ff9b::/96 was not unwrapped. The advisory GHSA-38j4-j742-j7r3 (published 2026-11-18, low, CWE-918) treats that as a vulnerability: on a network with a NAT64 path, an address such as http://[64:ff9b::a9fe:a9fe]/ passed the guard although it carries an internal IPv4 address. Its reporter showed the wrong classification in a unit test with stubbed network calls and states that no end-to-end connection was demonstrated. Version 2.3.1 checks the embedded IPv4 address. No exploitation or victim is reported.

### Observed or reported sequence

1. A URL that points to a loopback, private or link-local address, or to a public address that redirects there, reaches the tool's data argument. The finder names prompt injection through content the model reads as one way; the published runs that reached a loopback service called the tool directly.
2. Before 2.1.0 the tool fetches the URL without checking the address. From 2.1.0 to before 2.3.1 it refuses non-public addresses but accepts an internal IPv4 address wrapped in the NAT64 prefix, which can connect only where a NAT64 gateway exists.
3. The response is compressed and returned to the MCP client as a resource, where it can be read.

### Controls reported as holding

- With GZIP_ALLOWED_DOMAINS set, the tool refused a direct request to a host outside the list in the second reproduction, but it still followed a redirect from a listed host to an unlisted one.
- The guard released in 2.1.0 refused loopback, private, link-local, IPv4-mapped and other listed address forms, on the first request and on redirects, in the maintainers' tests; it did not cover the NAT64 prefix until 2.3.1. The fixes were not independently tested.

## Related records

- Related record: [mcp-server-fetch-ssrf-guard-ipv6-site-local-fec0-classified-public-cve-2026-134492](../mcp-server-fetch-ssrf-guard-ipv6-site-local-fec0-classified-public-cve-2026-134492/README.md)
- Related record: [mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj](../mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj/README.md)
- Related record: [windows-mcp-scrape-tool-ssrf-guard-dns-rebinding-toctou-bypass-cve-2026-154174](../windows-mcp-scrape-tool-ssrf-guard-dns-rebinding-toctou-bypass-cve-2026-154174/README.md)
- Related record: [mcp-server-fetch-no-destination-check-url-or-redirect-returns-loopback-internal-content-cve-2026-104120](../mcp-server-fetch-no-destination-check-url-or-redirect-returns-loopback-internal-content-cve-2026-104120/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. A finder's report of 2026-09-04 shows the gzip-file-as-resource tool of @modelcontextprotocol/server-everything 2026.1.26, driven over MCP stdio, fetching a loopback URL from its tool argument and returning the test body; a second user reproduced this on 2026-10-18 at a commit of version 1.0.0 and showed that a redirect from an allow-listed name also reached loopback. The maintainers' pull request 5295 confirms that the tool fetched loopback, private and link-local addresses by default and adds an address guard, first released in 2.1.0. Their later advisory GHSA-38j4-j742-j7r3 (published 2026-11-18, severity low, no CVE listed) states that this guard still classified the NAT64 prefix 64:ff9b::/96 as public until 2.3.1; that gap was shown only at the classification step, and no connection through a NAT64 gateway was demonstrated. The two states form one record because the same control fails in both: the destination check on one tool, first absent and then incomplete. The case is in scope because the fetch target is an MCP tool argument, which a model supplies in normal use. No source shows a model choosing such a URL under attack; the finder describes prompt injection as the route. The destination control is routed to Cn-1 (network scope of a tool), as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (server-everything, gzip, NAT64, SSRF); that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; test runs on a local sentinel do not meet that gate and carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The tool's only host restriction was an optional domain list that was empty by default and then allowed every domain, with no check for internal addresses. [Source](https://github.com/modelcontextprotocol/servers/issues/4492#issuecomment-5535722880:~:text=SSRF%20in%20the%20everything%20server): Comment 5535722880, second report: Summary and Details
- **Reach:** Anyone. The finder states that the URL comes from tool arguments the model produces and that prompt injection can steer it. [Source](https://github.com/modelcontextprotocol/servers/issues/4492#issuecomment-5535722880:~:text=SSRF%20in%20the%20everything%20server): Comment 5535722880, second report: Impact
- **Impact:** Data or action. In the finder's run a tool call with a loopback address returned the body of an internal test service to the caller. [Source](https://github.com/modelcontextprotocol/servers/issues/4492#issuecomment-5535722880:~:text=SSRF%20in%20the%20everything%20server): Comment 5535722880, second report: PoC, tool result
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers issue 4492, comment of 2026-09-04 — SSRF in the everything server's gzip-file-as-resource tool (finder's report and proof of concept)](https://github.com/modelcontextprotocol/servers/issues/4492#issuecomment-5535722880:~:text=SSRF%20in%20the%20everything%20server)
- [modelcontextprotocol/servers issue 5130, comment of 2026-10-18 — independent runtime reproduction at commit bbb701e](https://github.com/modelcontextprotocol/servers/issues/5130#issuecomment-6246529340)
- [Everything server package.json at commit bbb701e (version 1.0.0)](https://github.com/modelcontextprotocol/servers/blob/bbb701e7ac1e57f3edd1c2836b94c5457eaf7b9c/src/everything/package.json)
- [modelcontextprotocol/servers pull request 5295 — fix(everything): gzip-file-as-resource refuses non-public addresses on every hop (merged 2026-10-27)](https://github.com/modelcontextprotocol/servers/pull/5295)
- [modelcontextprotocol/servers release v2.2.0 — server-everything 2.1.0 (published 2026-10-28)](https://github.com/modelcontextprotocol/servers/releases/tag/v2.2.0)
- [modelcontextprotocol/servers repository security advisory GHSA-38j4-j742-j7r3 — gzip fetch SSRF guard treats the NAT64 well-known prefix as public (published 2026-11-18)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-38j4-j742-j7r3)
- [modelcontextprotocol/servers release v2.5.0 — server-everything 2.3.1 (published 2026-11-18)](https://github.com/modelcontextprotocol/servers/releases/tag/v2.5.0)
- [CVE-2026-104120 record (CNA VulDB, published 2026-10-02; describes mcp-server-fetch code and also names server-everything)](https://cveawg.mitre.org/api/cve/CVE-2026-104120)
- [npm registry metadata for @modelcontextprotocol/server-everything (version list and dates, read 2026-12-24)](https://registry.npmjs.org/@modelcontextprotocol/server-everything)
- [Everything MCP Server README at tag v2.5.0 (purpose of the package and gzip-file-as-resource settings)](https://github.com/modelcontextprotocol/servers/blob/v2.5.0/src/everything/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
