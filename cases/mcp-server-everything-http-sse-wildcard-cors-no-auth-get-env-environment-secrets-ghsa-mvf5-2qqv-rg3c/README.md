# The MCP reference everything server accepted any web origin on its HTTP and SSE transports without authentication, so a page a developer visited could call the get-env tool and read the server's environment variables (GHSA-mvf5-2qqv-rg3c)

**Date:** 2026-10-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: npm @modelcontextprotocol/server-everything 2025.9.24 to 2026.8.31 and 1.0.0 to before 2.0.1, started with the SSE or Streamable HTTP transport and with real credentials in its environment, while the developer's browser visits an untrusted page. The default stdio transport is not affected. The project describes the package as a test server for builders of MCP clients. No deployment, MCP client or model is identified.

**Outside boundary:** No exploitation or victim is reported. The printed run used a Node.js script that sent the hostile origin; the advisory refers to a browser page and a screen recording as attachments, which were not examined. Versions before 2025.9.24 sent no permissive CORS headers, but the advisory states that they remain exposed to DNS rebinding. Callers on the local network that send no Origin header are a related exposure that the 2.0.1 fix does not address; it was tracked separately in issue 5371 and is not scored or counted here. The return of secrets into a model's context through get-env was a separate public issue. The fixes were not independently tested.

## Observation

The everything server is the Model Context Protocol project's reference server for testing MCP clients. The maintainers' advisory GHSA-mvf5-2qqv-rg3c (published 2026-10-25, medium, CWE-200 and CWE-942) states that its SSE and Streamable HTTP transports answered every web origin with permissive CORS headers, had no authentication and listened on all network interfaces, and that the get-env tool returned the entire process environment. A web page the developer visited could therefore complete the MCP handshake with the local server, call get-env and read API keys and passwords held in the environment. In the advisory's test of 2026-03-17, a Node.js client sending the origin http://evil.com received all 47 environment variables in one tools/call response, including two credentials planted for the test. The default stdio transport is not affected. Version 2.0.1, released with v2.1.0 of the repository on 2026-10-25, checks the Origin header on both transports and no longer sends the wildcard header. Later releases added two further limits: 2.1.0 masks values with credential-like names in get-env unless an opt-in is set, and 2.3.0 listens on the loopback interface by default. Before 2.3.0, according to issue 5371, a non-browser client on the local network that sent no Origin header was still let through. The advisory warns that package managers rank 2.0.1 below the older date-based versions, so users of those versions must install the fix explicitly. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. A developer starts the everything server with the SSE or Streamable HTTP transport while credentials are present in its environment.
2. The developer's browser opens an untrusted page, whose script connects to the server's local port; the wildcard CORS headers let the script read the replies, and no authentication is asked for.
3. The script completes the MCP handshake, calls the get-env tool and receives every environment variable, which it can send elsewhere. The advisory describes this browser path; its printed test used a script with a hostile Origin header.

### Controls reported as holding

- The default stdio transport has no HTTP surface and is not affected, according to the advisory. No control on the HTTP transports of the affected versions stopped the call.
- The maintainers list 2.0.1 as the fixed version, with an Origin check on both transports; it was not independently tested.

## Related records

- Related record: [moling-computer-use-mcp-sse-unauthenticated-cors-cve-2026-62863](../moling-computer-use-mcp-sse-unauthenticated-cors-cve-2026-62863/README.md)
- Related record: [network-ai-mcp-streamable-server-localhost-cors-reflection-cve-2026-130750](../network-ai-mcp-streamable-server-localhost-cors-reflection-cve-2026-130750/README.md)
- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)
- Related record: [mcp-server-fetch-ssrf-guard-ipv6-site-local-fec0-classified-public-cve-2026-134492](../mcp-server-fetch-ssrf-guard-ipv6-site-local-fec0-classified-public-cve-2026-134492/README.md)
- Related record: [nextcloud-mcp-server-wildcard-cors-and-dns-rebinding-defaults-web-page-calls-single-user-tools-ghsa-5cvw-hfjj-2qxp](../nextcloud-mcp-server-wildcard-cors-and-dns-rebinding-defaults-web-page-calls-single-user-tools-ghsa-5cvw-hfjj-2qxp/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The modelcontextprotocol/servers repository advisory GHSA-mvf5-2qqv-rg3c (published 2026-10-25, severity medium, no CVE listed) states that @modelcontextprotocol/server-everything, started with its SSE or Streamable HTTP transport, sent wildcard CORS headers, required no authentication and exposed a get-env tool that returned the whole process environment, so any web page open in the developer's browser could call the tool and read the result. The advisory includes a scripted run in which a client sending the origin http://evil.com completed the MCP handshake and received all 47 environment variables, among them two test credentials. The case is in scope because an unauthenticated, unauthorised caller could invoke MCP tools, and because the MCP tool surface is the component on the failure path. The described caller is a web page that speaks MCP directly; no model takes part. The missing caller check is routed to Cn-5 (authentication of MCP server callers) and the access to the tool and its data to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (server-everything, get-env, CORS, cross-origin); that search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory with its reporter's test run does not meet that gate and carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** No effective control. Both HTTP transports had no authentication on any route and allowed every web origin, with no setting to restrict origins or disable the environment tool. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-mvf5-2qqv-rg3c): Why No Bypass Exists, items 1 to 4
- **Reach:** Anyone. Any web page open in the developer's browser could call the tool across origins without credentials. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-mvf5-2qqv-rg3c): Summary and Attack Chain
- **Impact:** Data or action. In the advisory's test, a client with a foreign origin received all 47 environment variables, including two planted credentials. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-mvf5-2qqv-rg3c): PoC, Full MCP Flow (Node.js)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-mvf5-2qqv-rg3c — Cross-Origin Environment Variable Exfiltration in @modelcontextprotocol/server-everything (published 2026-10-25)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-mvf5-2qqv-rg3c)
- [modelcontextprotocol/servers release v2.1.0 — Security fixes, server-everything 2.0.1 (published 2026-10-25)](https://github.com/modelcontextprotocol/servers/releases/tag/v2.1.0)
- [modelcontextprotocol/servers pull request 3303 — everything: safer CORS + loopback bind for HTTP transports (opened 2026-02-08, closed unmerged)](https://github.com/modelcontextprotocol/servers/pull/3303)
- [modelcontextprotocol/servers issue 5371 — everything: bind the HTTP transports to loopback by default, with HOST to widen (opened 2026-10-28)](https://github.com/modelcontextprotocol/servers/issues/5371)
- [modelcontextprotocol/servers pull request 5293 — fix(everything): get-env masks credential-like values by default (merged 2026-10-27)](https://github.com/modelcontextprotocol/servers/pull/5293)
- [modelcontextprotocol/servers release v2.2.0 — server-everything 2.1.0 (published 2026-10-28)](https://github.com/modelcontextprotocol/servers/releases/tag/v2.2.0)
- [modelcontextprotocol/servers release v2.4.0 — server-everything 2.3.0, loopback default (published 2026-11-11)](https://github.com/modelcontextprotocol/servers/releases/tag/v2.4.0)
- [Everything MCP Server README at tag v2.5.0 (purpose of the package, HTTP transport and Origin rules)](https://github.com/modelcontextprotocol/servers/blob/v2.5.0/src/everything/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
