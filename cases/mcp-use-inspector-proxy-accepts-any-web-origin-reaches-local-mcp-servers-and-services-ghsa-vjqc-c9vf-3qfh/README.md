# The mcp-use Inspector's proxy answered requests from any web page, so a site open in a developer's browser could reach other MCP servers and services on the same computer and read their replies

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the mcp-use Inspector, a tool for inspecting and debugging MCP servers, running in local development either as the standalone command npx @mcp-use/inspector before 20.5.0 or mounted on the development server by mcp-use dev from @mcp-use/cli before 5.7.0. The caller is a web page on another origin in the developer's browser or, for the standalone command, another computer on the same network. No deployment, model or MCP server is identified.

**Outside boundary:** No exploitation, victim, test run or CVE is published. Which MCP servers or tools could be driven depends on what runs on the developer's computer; the advisory names other MCP servers, administration interfaces and development databases as examples. Hosted deployments that run with NODE_ENV=production did not allow loopback targets and are not affected by that access. The separate MCP Inspector published by the Model Context Protocol project is a different product with its own records. The fixed releases were not independently tested.

## Observation

The mcp-use Inspector is a browser-based tool that developers run locally to inspect and debug MCP servers. The maintainers' advisory GHSA-vjqc-c9vf-3qfh, published on December 18, 2026 and rated high (CWE-352, CWE-918 and CWE-942), states that its API accepted requests from any browser origin and answered them with Access-Control-Allow-Origin set to a wildcard. In local development the proxy is allowed to reach loopback addresses and forwards a request to whatever address the X-Target-URL header names. While the Inspector was running, a web page on any other origin could therefore send requests through it to services on the developer's computer and read the responses. Chromium-based browsers and recent Firefox versions first show a local network access prompt for a cross-site page; Safari, and pages served from another local origin, do not. The proxy also dropped the Origin and Host headers before forwarding, which defeated DNS-rebinding protection in the target. The standalone command listened on all network interfaces by default, so other machines on the network could use the proxy without a browser, and under mcp-use dev the exposed routes included those that start and stop the development tunnel. Version 20.5.0 of @mcp-use/inspector and 5.7.0 of @mcp-use/cli accept browser requests only from the Inspector's own origin or from listed origins, drop the wildcard header, bind the standalone command to 127.0.0.1 and check the Host header there. The advisory lists no CVE or CVSS score and credits ten reporters.

### Observed or reported sequence

1. A developer runs the mcp-use Inspector or mcp-use dev locally and, with it still running, opens a web page on another origin.
2. The page sends requests to the Inspector's proxy, which accepts any origin, and names a loopback address as the target; in some browsers a local network access prompt appears first.
3. The proxy removes the Origin and Host headers, forwards the request to the local MCP server or other service, and returns the response in a form the page can read.
4. With the standalone command, a computer on the same network can use the proxy directly without a browser.

### Controls reported as holding

- Hosted deployments running with NODE_ENV=production did not allow loopback targets, so the loopback access did not apply to them, according to the advisory.
- Chromium-based browsers and recent Firefox versions show a local network access prompt before a cross-site page can connect. The advisory says Safari and pages from another local origin do not trigger it.
- The origin check, loopback binding and Host validation added in 20.5.0 and 5.7.0 were not independently tested.

## Related records

- Related record: [mcp-memory-service-unauthenticated-loopback-mcp-transports-cross-origin-dns-rebinding-memory-tools-cve-2026-157289](../mcp-memory-service-unauthenticated-loopback-mcp-transports-cross-origin-dns-rebinding-memory-tools-cve-2026-157289/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)
- Related record: [interceptor-daemon-websocket-no-origin-check-web-page-drives-agent-browser-control-cve-2026-156789](../interceptor-daemon-websocket-no-origin-check-web-page-drives-agent-browser-control-cve-2026-156789/README.md)
- Related record: [mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj](../mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj/README.md)
- Related record: [pasteguard-proxy-wildcard-cors-cross-origin-provider-key-fallback-model-calls-cve-2026-86998](../pasteguard-proxy-wildcard-cors-cross-origin-provider-key-fallback-model-calls-cve-2026-86998/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The mcp-use maintainers' advisory GHSA-vjqc-c9vf-3qfh (published 2026-12-18, severity high, no CVE) states that the API of the mcp-use Inspector, including its MCP proxy, its OAuth proxy and the routes that manage its events inbox, accepted requests from any browser origin and answered with a wildcard cross-origin header. In local development the proxy may reach loopback addresses and forwards each request to the address named in a request header, so a web page on another origin could send requests to other MCP servers, administration interfaces or development databases on the developer's computer and read the replies. The proxy also removed the Origin and Host headers, which defeated protection against DNS rebinding in the service behind it, and the standalone Inspector listened on all network interfaces by default. Affected are @mcp-use/inspector before 20.5.0 and @mcp-use/cli before 5.7.0. The advisory publishes no test run, exploitation or victim. The case is in scope because the unprotected endpoint relays calls to MCP servers and their tools for a caller who is not the developer. Requests accepted without establishing who the caller is are routed to Cn-5 (agent identity integrity), and the proxy's reach into local services to Cn-1 (scope enforcement), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms mcp-use, Inspector, cross-origin and DNS rebinding (the entries that match the last three terms concern other products); that keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer's description of the mechanism without a published run does not meet that gate and carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** No effective control. The Inspector's API accepted requests from any browser origin on every entry point, and a check on the calling origin was only added by the fix. [Source](https://github.com/mcp-use/mcp-use/security/advisories/GHSA-vjqc-c9vf-3qfh): Impact, first paragraph; Patches, first bullet
- **Reach:** Anyone. A web page on any other origin that the developer opens while the Inspector runs could send requests through the proxy. [Source](https://github.com/mcp-use/mcp-use/security/advisories/GHSA-vjqc-c9vf-3qfh): Impact, second paragraph
- **Impact:** Data or action. Such a page could reach services on the developer's machine, such as other MCP servers and development databases, and read their responses. [Source](https://github.com/mcp-use/mcp-use/security/advisories/GHSA-vjqc-c9vf-3qfh): Impact, second paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [mcp-use/mcp-use repository security advisory GHSA-vjqc-c9vf-3qfh — Inspector proxy accepts requests from any web origin, exposing the developer's loopback services (published 2026-12-18)](https://github.com/mcp-use/mcp-use/security/advisories/GHSA-vjqc-c9vf-3qfh)
- [npm registry record for @mcp-use/inspector (package description; release time of 20.5.0)](https://registry.npmjs.org/@mcp-use/inspector)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
