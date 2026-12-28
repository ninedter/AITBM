# LongMemory's startup check for an API key was skipped for the IPv6 wildcard address and for serve command-line overrides, so an exposed server gave unauthenticated callers owner access to stored agent memory

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the LongMemory server (longmemory on npm, a self-hosted memory store for LLM applications and agents) up to 2.1.3, without an API key and without control mode, started either (a) with LONGMEMORY_HOST or its older alias set to '::', or (b) through longmemory serve with a non-loopback --host or with --mcp-http. The caller is any host that can reach the port. Neither configuration is the default. No deployment, agent or model is identified.

**Outside boundary:** These are maintainer-published advisories with test-server requests; no exploitation or victim is stated and no CVE is listed. The default bind is 127.0.0.1, control mode uses per-user tokens and is not affected by the '::' defect, and the second advisory states that the official Dockerfile and Compose file refuse to start without a key. In the second advisory the reporter did not perform a public bind and used a loopback address and a dry run instead. The missing Host check on the default local server and the dashboard proxy defect are separate records, and the team-space read advisories are different controls. Release 2.1.4 was not independently tested.

## Observation

GHSA-5cgj-33x7-4738 (published 2026-12-22, severity high, CWE-20 and CWE-306) states that src/server/config.ts lists '::' among the loopback hosts, so with LONGMEMORY_HOST='::' and no LONGMEMORY_API_KEY the server starts and listens on every interface, and the authentication step returns the built-in owner identity when no key is configured. The reporter's test on 2.1.3 sent requests without credentials over the computer's non-loopback address: GET /v1/whoami returned the owner role, POST /v1/ingest stored a marker memory and POST /v1/recall returned it. With 0.0.0.0 the server refused to start, and with a key set the same request drew 401. GHSA-8whw-xm89-mxh8 (published 2026-12-22, severity medium, CWE-306 and CWE-696) states that longmemory serve checks the settings from the environment and then merges the --host and --mcp-http options without checking again. The reporter's test started a server with --mcp-http and no key on loopback; it stored and returned a memory over REST and answered an MCP initialize request and a tools/call for longmemory_who_am_i with the owner role, although the environment-variable route refused to start. A dry run with --host 0.0.0.0 was accepted with authentication off. Both advisories list affected versions up to 2.1.3 and no patched version, but the notes for release 2.1.4, published the same day, name both advisories as closed: wildcard and routable binds now require a key, and serve repeats the check after the overrides.

### Observed or reported sequence

1. An operator exposes a LongMemory server up to 2.1.3 without an API key, either with LONGMEMORY_HOST='::' or with longmemory serve and a non-loopback --host.
2. The startup check that should refuse this configuration passes, because it counts '::' as loopback or because it ran before the command-line options were applied.
3. Any host that can reach the port calls the REST API, and in the second case the MCP endpoint when --mcp-http is set, and is treated as the owner, so it can read stored memories and write new ones.

### Controls reported as holding

- The check did refuse 0.0.0.0 set through the environment, and MCP over HTTP enabled through the environment, when no key was configured, per the reporter's control runs.
- With an API key set, the unauthenticated request to the '::' server returned 401 in the reporter's control run. The changes in 2.1.4 were not independently tested.

## Related records

- Related record: [longmemory-local-http-server-no-host-check-dns-rebinding-web-page-reads-and-writes-agent-memory-ghsa-w2xq-8p5x-38wq](../longmemory-local-http-server-no-host-check-dns-rebinding-web-page-reads-and-writes-agent-memory-ghsa-w2xq-8p5x-38wq/README.md)
- Related record: [longmemory-dashboard-proxy-dot-segments-bypass-path-allowlist-reach-mcp-endpoint-with-server-api-key-ghsa-jg67-4fc9-jcv3](../longmemory-dashboard-proxy-dot-segments-bypass-path-allowlist-reach-mcp-endpoint-with-server-api-key-ghsa-jg67-4fc9-jcv3/README.md)
- Related record: [mcp-memory-service-sse-and-streamable-http-entry-point-unauthenticated-agent-memory-tools-cve-2026-157276](../mcp-memory-service-sse-and-streamable-http-entry-point-unauthenticated-agent-memory-tools-cve-2026-157276/README.md)
- Related record: [mempalace-unauthenticated-loopback-mcp-server-mine-arbitrary-path-file-read-and-agent-memory-write-cve-2026-155676](../mempalace-unauthenticated-loopback-mcp-server-mine-arbitrary-path-file-read-and-agent-memory-write-cve-2026-155676/README.md)
- Related record: [prism-coder-http-bridge-unauthenticated-mcp-gateway-project-memory-read-write-cve-2026-97392](../prism-coder-http-bridge-unauthenticated-mcp-gateway-project-memory-read-write-cve-2026-97392/README.md)

## Scoring disposition

Cn-5 and Cn-9 remain unscored. Evidence classification: Advisory. Two LongMemory maintainer advisories, both published on 2026-12-22 for versions up to 2.1.3 with no CVE listed, describe two ways past the same startup check, which is meant to refuse an exposed server that has no API key. GHSA-5cgj-33x7-4738 (severity high) states that the check treated the IPv6 wildcard address '::' as a loopback address, so a server bound to every network interface started without a key. GHSA-8whw-xm89-mxh8 (severity medium) states that longmemory serve ran the check before it applied the --host and --mcp-http command-line options and did not repeat it. In both cases a server without a key treats every caller as the built-in owner. The failed check, the missing key, the unauthenticated caller and the owner access to the memory store are common to both; the trigger differs, and only the second advisory shows the MCP endpoint answering without a key. Each advisory publishes requests against a running test server. No deployment observation, exploitation or victim is published. The case is in scope because the missing authentication opens an agent's persistent memory and, in the second advisory, MCP tool calls. Unauthenticated callers accepted as the owner are routed to Cn-5 and ungated writes to long-term agent memory to Cn-9, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer-published reports with test-server requests do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. With the host set to '::' and no API key, the startup check that requires a key for exposed servers did not fire, and requests were then served as the built-in owner with no credential check. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-5cgj-33x7-4738): Summary; Vulnerable code (config.ts:64, auth.ts:47); Control experiments
- **Reach:** Anyone. Any host that can reach the port can send requests without credentials; the test sent them from the computer's non-loopback network address with no authorization header. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-5cgj-33x7-4738): Reproduction: 'Unauthenticated request from the host's non-loopback LAN address'; CVSS AV:N/PR:N
- **Impact:** Data or action. An unauthenticated client received the owner role, stored a marker memory and read it back; the advisory states such callers can read, write, recall and archive the whole memory store. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-5cgj-33x7-4738): Reproduction outputs (whoami 200, ingest 201, recall 200); Impact
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [CaviraOSS/LongMemory repository security advisory GHSA-5cgj-33x7-4738 — LONGMEMORY_HOST='::' misclassified as loopback bypasses mandatory API key (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-5cgj-33x7-4738)
- [CaviraOSS/LongMemory repository security advisory GHSA-8whw-xm89-mxh8 — serve --host/--mcp-http overrides bypass API-key exposure guard (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-8whw-xm89-mxh8)
- [CaviraOSS/LongMemory release V2.1.4 — release notes listing the closed advisories (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/releases/tag/V2.1.4)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
