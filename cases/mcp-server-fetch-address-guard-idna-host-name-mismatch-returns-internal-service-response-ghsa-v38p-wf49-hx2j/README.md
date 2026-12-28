# The MCP reference fetch server's address guard checked a different form of an internationalized host name than the one it connected to, so a crafted domain returned an internal service's response (GHSA-v38p-wf49-hx2j)

**Date:** 2026-10-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: PyPI mcp-server-fetch 2026.10.10 to 2026.10.19 in its default settings, without --allow-private-ips and without a proxy, serving an MCP client. The reporter's run used 2026.10.10 with httpx 0.28.1 and Python 3.12.15. The attacker controls a domain and needs the server to fetch a URL on it, directly or through a redirect. No deployment or model is identified.

**Outside boundary:** No exploitation or victim is reported, and no real metadata service was reached. The state before 2026.10.10, when the server had no address guard, is a separate record. The same release fixed a NAT64 classification gap (GHSA-66qx-2266-pmj6) and a robots.txt gap (GHSA-3jqg-r5pp-rmp2), which are different defects. DNS rebinding between check and connection is a limitation that the README documents; the advisory states that this flaw needs no timing. Version 2026.10.24 was not independently tested.

## Observation

From 2026.10.10, mcp-server-fetch refuses loopback, private, link-local and cloud metadata addresses by default. The advisory GHSA-v38p-wf49-hx2j states that the guard passed the decoded Unicode form of a host name to Python's resolver, which applied the older IDNA 2003 rules, while the HTTP library connected to the IDNA 2008 form. For a name containing the German letter ß, the guard looked up the spelling with 'ss' and the client connected to a different name, xn--fa-hia in the example. A domain owner could give the first name a public address and the second an internal one. A related path skipped the check altogether when the first name did not exist. Both applied to the URL in the tool call and to every redirect. The reporter ran the real server in one container with a test DNS server and a local stub service. It refused 127.0.0.1 and an ordinary name that resolved to it, but returned the stub's test credentials for three internationalized addresses. The advisory states that the response goes back to the model, that the attacker needs the model to fetch the URL through prompt injection or a user request, and that reach depends on where the server runs. The affected range is 2026.10.10 to 2026.10.19. Version 2026.10.24, published on 2026-10-25, checks the exact name that the connection uses. The advisory lists no CVE, and no exploitation or victim is reported.

### Observed or reported sequence

1. An attacker who controls a domain gives two forms of one internationalized host name different addresses: a public one for the form the guard looks up and an internal one for the form the client connects to.
2. The model or a user has the fetch tool open a URL on that name, or a page redirects to it. The advisory names prompt injection in fetched content as one way; the published run set the URL directly.
3. The guard approves the public answer, the client connects to the internal address, and the response is returned as the tool result.

### Controls reported as holding

- In the reporter's run the guard refused http://127.0.0.1 and an ordinary host name that resolved to 127.0.0.1. It did not stop the internationalized names.
- The advisory states that the bypass works only with characters that the HTTP library's encoder accepts. The corrected check in 2026.10.24 was not independently tested.

## Related records

- Related record: [mcp-server-fetch-no-destination-check-url-or-redirect-returns-loopback-internal-content-cve-2026-104120](../mcp-server-fetch-no-destination-check-url-or-redirect-returns-loopback-internal-content-cve-2026-104120/README.md)
- Related record: [mcp-server-fetch-ssrf-guard-ipv6-site-local-fec0-classified-public-cve-2026-134492](../mcp-server-fetch-ssrf-guard-ipv6-site-local-fec0-classified-public-cve-2026-134492/README.md)
- Related record: [crewai-ssrf-guard-parser-differential-scrapewebsitetool-cve-2026-120630](../crewai-ssrf-guard-parser-differential-scrapewebsitetool-cve-2026-120630/README.md)
- Related record: [smallcode-web-fetch-ssrf-guard-ipv4-mapped-ipv6-and-browser-redirect-cloud-metadata-bypass-cve-2026-158899](../smallcode-web-fetch-ssrf-guard-ipv4-mapped-ipv6-and-browser-redirect-cloud-metadata-bypass-cve-2026-158899/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The modelcontextprotocol/servers repository advisory GHSA-v38p-wf49-hx2j (published 2026-10-25, severity medium, no CVE listed) states that the address guard in mcp-server-fetch 2026.10.10 to 2026.10.19 looked up one form of an internationalized host name while the HTTP client connected to another. The owner of a domain could point the first form at a public address and the second at an internal one. In the reporter's run the real server, driven over stdio, returned the response of a loopback service that stood in for a metadata endpoint, while the guard refused the plain loopback address. No deployment, exploitation or victim is published. The case is in scope because the guard controls the destination of a fetch whose URL is an MCP tool argument; the advisory describes a model-supplied URL, for example one planted by prompt injection, as the case the guard exists for. No published run used a model. The destination guard is routed to Cn-1 (network scope of a tool), as a candidate only. This is a different defect from the address-classification gaps recorded for the same guard: here the guard checked the wrong name, not the wrong address range. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (mcp-server-fetch, fetch server, GHSA-v38p-wf49-hx2j, IDNA, internationalized, SSRF); that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's container test does not meet that gate and carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The default private-address guard looked up one form of an internationalized host name while the server connected to another, so the name actually used was never checked and an internal service's response was returned. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-v38p-wf49-hx2j): GHSA-v38p-wf49-hx2j, Summary and Details ('the hook and the connection resolve different names'; proxy-only branch 'skips the check when the hook's lookup fails'); Proof of concept table
- **Reach:** Anyone. The attacker needs only a domain and a link that the model fetches, for example one planted by prompt injection in fetched content. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-v38p-wf49-hx2j): Impact, first paragraph and Limits
- **Impact:** Data or action. In the reporter's run the fetch tool returned an internal test service's response, including its test credentials, for three such URLs. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-v38p-wf49-hx2j): Proof of concept, results table
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-v38p-wf49-hx2j — fetch: private-address guard bypass via IDNA hostnames (check and connect resolve different names) (published 2026-10-25)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-v38p-wf49-hx2j)
- [modelcontextprotocol/servers release v2.1.0 — Security fixes, mcp-server-fetch 2026.10.24 (published 2026-10-25)](https://github.com/modelcontextprotocol/servers/releases/tag/v2.1.0)
- [mcp-server-fetch source at tag v1.0.0 (package 2026.10.10) — server.py, address guard](https://github.com/modelcontextprotocol/servers/blob/v1.0.0/src/fetch/src/mcp_server_fetch/server.py)
- [mcp-server-fetch source at tag v2.1.0 (package 2026.10.24) — server.py, address guard](https://github.com/modelcontextprotocol/servers/blob/v2.1.0/src/fetch/src/mcp_server_fetch/server.py)
- [mcp-server-fetch README at tag v1.0.0 — CAUTION block and 'Customization - Private addresses'](https://github.com/modelcontextprotocol/servers/blob/v1.0.0/src/fetch/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
