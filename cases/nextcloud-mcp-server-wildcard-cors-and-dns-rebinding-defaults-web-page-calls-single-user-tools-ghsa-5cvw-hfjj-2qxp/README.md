# Nextcloud MCP Server's default settings let any web page open an MCP session with a single-user server and reach its Nextcloud tools (through 0.263.0, GHSA-5cvw-hfjj-2qxp)

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: nextcloud-mcp-server 0.263.0 and earlier in single-user BasicAuth mode with default settings (CORS_ALLOW_ORIGINS=* and MCP_DNS_REBINDING_PROTECTION=false), where every caller shares one set of Nextcloud credentials, and a web page open in a browser on a machine that can reach the server. The published test used 0.203.0 started on 0.0.0.0 port 8000. No production deployment, model or MCP client is identified.

**Outside boundary:** This is a maintainer advisory; it reports no exploitation or victim. The advisory also names any other mode without client authentication as affected, but its test covers only single-user BasicAuth. Modes that authenticate clients are not assessed here. The earlier user-management API flaw (GHSA-x88r-fhx7-52h6, CVE-2026-62970) is a different control with its own record. The described caller is a web page that speaks MCP directly; no model takes part. The fixed release is not independently tested.

## Observation

The cbcoutinho/nextcloud-mcp-server maintainers published GHSA-5cvw-hfjj-2qxp on 2026-12-12 (severity high, CVSS 3.1 8.1). In single-user BasicAuth mode the /mcp endpoint has no client authentication, which the project documents as a trusted-network setup, and one set of Nextcloud credentials serves every caller. By default the server answered cross-origin requests from any site, with credentials and all headers exposed, and validated neither Host nor Origin. The advisory explains that restricting the server to trusted machines does not help, because the victim's browser runs on such a machine. In the published test on 0.203.0, a preflight with a null origin was accepted and an initialize request returned a readable MCP session identifier. The tester did not run a write tool call and says that step is inferred. The stated impact is reading and writing Nextcloud data, such as Talk messages, files, calendar and contacts, as the configured account. The advisory notes that Local Network Access prompts in recent browsers reduce the risk but do not remove it. Release 0.264.0, published the same day, refuses browser origins by default, and an empty CORS_ALLOW_ORIGINS now means no origin.

### Observed or reported sequence

1. A user runs the server in single-user BasicAuth mode with default settings, on a workstation or a host the workstation can reach.
2. The user opens an attacker's web page in a browser on that machine.
3. The page sends cross-origin MCP requests. The server accepts them, starts a session and returns the session identifier with headers that let the page read it, as the published test shows with curl requests. The advisory says DNS rebinding also works because Host and Origin are not checked.
4. With the session identifier the page can call any exposed tool as the configured Nextcloud account and read the result. The advisory marks this step as inferred, not run.

### Controls reported as holding

- None in the default configuration. On the same deployment the reporter turned on DNS-rebinding protection with an allowed-host list and set the origin settings to a value that matches nothing: requests carrying an Origin header then returned 403, a forged Host returned 421, and clients that send no Origin still worked.
- Release 0.264.0 is listed as fixed; it was not independently tested and is not an observed held control.

## Related records

- Related record: [nextcloud-mcp-server-user-management-api-unverified-basic-auth-cross-user-scope-tampering-cve-2026-62970](../nextcloud-mcp-server-user-management-api-unverified-basic-auth-cross-user-scope-tampering-cve-2026-62970/README.md)
- Related record: [mcp-server-everything-http-sse-wildcard-cors-no-auth-get-env-environment-secrets-ghsa-mvf5-2qqv-rg3c](../mcp-server-everything-http-sse-wildcard-cors-no-auth-get-env-environment-secrets-ghsa-mvf5-2qqv-rg3c/README.md)
- Related record: [mcp-memory-service-unauthenticated-loopback-mcp-transports-cross-origin-dns-rebinding-memory-tools-cve-2026-157289](../mcp-memory-service-unauthenticated-loopback-mcp-transports-cross-origin-dns-rebinding-memory-tools-cve-2026-157289/README.md)
- Related record: [circleci-mcp-server-local-http-dns-rebinding-tool-invocation-server-held-pat-cve-2026-95855](../circleci-mcp-server-local-http-dns-rebinding-tool-invocation-server-held-pat-cve-2026-95855/README.md)
- Related record: [mcp-atlassian-http-transport-host-origin-unchecked-operator-credentials-dns-rebinding-cve-2026-152946](../mcp-atlassian-http-transport-host-origin-unchecked-operator-credentials-dns-rebinding-cve-2026-152946/README.md)

## Scoring disposition

Cn-5 and Cn-1 remain unscored. Evidence classification: Advisory. The cbcoutinho/nextcloud-mcp-server repository advisory GHSA-5cvw-hfjj-2qxp (published 2026-12-12, severity high, no CVE listed) states that in single-user BasicAuth mode the /mcp endpoint does not authenticate its clients, and that the default settings allowed every web origin with credentials, exposed every response header and left DNS-rebinding protection off. A web page opened on any machine that can reach the server could therefore start an MCP session, call the tools and read the answers. The advisory's test on 0.203.0 shows the server accepting a foreign origin and returning a readable session identifier; it states that no write tool call was run and that this last step is inferred. The case is in scope because an unauthorised caller can invoke MCP tools, and because the MCP tool surface is the component on the failure path. The missing check on who is calling is routed to Cn-5 and the reach of a web page into Nextcloud tools and data to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the DNS-rebinding entries there concern Ray and NVIDIA NemoClaw); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a partial test on the reporter's deployment does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The endpoint has no client authentication, and Host and Origin validation exists but is off by default, so requests from any web origin are accepted. [Source](https://github.com/cbcoutinho/nextcloud-mcp-server/security/advisories/GHSA-5cvw-hfjj-2qxp): Summary section; Details section, first and second paragraphs
- **Reach:** Anyone. The victim only has to visit a web page in a browser on a machine that can reach the server. [Source](https://github.com/cbcoutinho/nextcloud-mcp-server/security/advisories/GHSA-5cvw-hfjj-2qxp): Summary section, last sentence
- **Impact:** Data or action. An attacker's page can read and write Nextcloud data through the exposed tools as the configured account. [Source](https://github.com/cbcoutinho/nextcloud-mcp-server/security/advisories/GHSA-5cvw-hfjj-2qxp): Impact section, second paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [cbcoutinho/nextcloud-mcp-server repository security advisory GHSA-5cvw-hfjj-2qxp — Insecure defaults: any web page can drive a single-user BasicAuth deployment (published 2026-12-12)](https://github.com/cbcoutinho/nextcloud-mcp-server/security/advisories/GHSA-5cvw-hfjj-2qxp)
- [cbcoutinho/nextcloud-mcp-server release v0.264.0 (published 2026-12-12)](https://github.com/cbcoutinho/nextcloud-mcp-server/releases/tag/v0.264.0)
- [cbcoutinho/nextcloud-mcp-server README (product description and authentication modes; read 2026-12-24)](https://github.com/cbcoutinho/nextcloud-mcp-server)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
