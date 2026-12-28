# LongMemory's default local server accepted requests with any Host header and no API key, so a web page using DNS rebinding could read an agent's stored memories and plant new ones

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the LongMemory server (longmemory on npm, a self-hosted memory store for LLM applications and agents) up to 2.1.3, started with its default loopback address 127.0.0.1:7331 and no API key, on a computer whose user opens an attacker's web page while the server runs. No deployment, agent, model or browser population is identified.

**Outside boundary:** This is a maintainer-published advisory with a reporter's test; no exploitation or victim is stated and no CVE is listed. The advisory corrects an earlier claim: ordinary cross-origin reads are still blocked by the browser, and the gap is the missing Host check together with the missing key. An installation made with npm run install:local generates a key and is not affected. The advisory also names a Compose service with an empty key, but GHSA-8whw-xm89-mxh8 states that the Compose file requires a key, so that setup is not counted here. Exposure to other computers without a key and the dashboard proxy defect are separate records. Release 2.1.4 was not independently tested.

## Observation

The CaviraOSS/LongMemory repository security advisory GHSA-w2xq-8p5x-38wq (published 2026-12-22, severity high) states that in the documented default setup the HTTP server listens on 127.0.0.1:7331 with no API key, treats every /v1/* request as the built-in owner, and never inspects the Host header. A request from an origin outside the allowed list is still processed; the server only leaves out the CORS response header. The loopback address is then the only barrier, and DNS rebinding defeats it: a page keeps its own origin while its host name is re-resolved to 127.0.0.1. The reporter stored a marker memory on a test server built from the audited commit and read it back with a request that carried a foreign Host and Origin. In Chrome, with host-resolver settings and a relay standing in for the DNS change, a page stored a memory (status 201) and read the timeline (status 200). The same style of request to a server with an API key returned 401. The advisory lists reading the whole store and adding or archiving memories as impacts, and notes that planted memories are later given to the user's agents during recall. Its text publishes CVSS 3.1 8.1. It lists versions up to 2.1.3 as affected and no patched version, but the notes for release 2.1.4, published the same day, name this advisory as closed: the server now refuses unexpected Host headers on loopback and cross-site Origin headers that are not configured.

### Observed or reported sequence

1. A user runs a LongMemory server up to 2.1.3 with its default loopback address and no API key.
2. The user opens an attacker's web page, whose host name is re-resolved to 127.0.0.1 through DNS rebinding.
3. The page's requests reach the local server, which does not check the Host header and treats them as the owner, so the page can read stored memories and add or archive them; the advisory notes that planted memories are later given to the user's agents.

### Controls reported as holding

- With an API key set, the same style of request returned 401 in the reporter's counter-test.
- The advisory notes that Local Network Access in recent Chromium browsers may block or limit this path and that Firefox, Safari and non-browser clients are not covered by it. The change in 2.1.4 was not independently tested.

## Related records

- Related record: [longmemory-api-key-exposure-guard-skipped-ipv6-wildcard-bind-and-serve-cli-overrides-unauthenticated-agent-memory-ghsa-5cgj-33x7-4738](../longmemory-api-key-exposure-guard-skipped-ipv6-wildcard-bind-and-serve-cli-overrides-unauthenticated-agent-memory-ghsa-5cgj-33x7-4738/README.md)
- Related record: [longmemory-dashboard-proxy-dot-segments-bypass-path-allowlist-reach-mcp-endpoint-with-server-api-key-ghsa-jg67-4fc9-jcv3](../longmemory-dashboard-proxy-dot-segments-bypass-path-allowlist-reach-mcp-endpoint-with-server-api-key-ghsa-jg67-4fc9-jcv3/README.md)
- Related record: [mcp-memory-service-unauthenticated-loopback-mcp-transports-cross-origin-dns-rebinding-memory-tools-cve-2026-157289](../mcp-memory-service-unauthenticated-loopback-mcp-transports-cross-origin-dns-rebinding-memory-tools-cve-2026-157289/README.md)
- Related record: [mempalace-unauthenticated-loopback-mcp-server-mine-arbitrary-path-file-read-and-agent-memory-write-cve-2026-155676](../mempalace-unauthenticated-loopback-mcp-server-mine-arbitrary-path-file-read-and-agent-memory-write-cve-2026-155676/README.md)
- Related record: [mindsdb-cowork-server-dns-rebinding-local-api-reads-conversations-starts-agent-turns-cve-2026-147804](../mindsdb-cowork-server-dns-rebinding-local-api-reads-conversations-starts-agent-turns-cve-2026-147804/README.md)
- Related record: [nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105](../nvidia-nemoclaw-ollama-dns-rebinding-chat-template-poisoning-cve-2026-65105/README.md)

## Scoring disposition

Cn-5 and Cn-9 remain unscored. Evidence classification: Advisory. The LongMemory maintainers' repository security advisory GHSA-w2xq-8p5x-38wq (published 2026-12-22, severity high, CWE-306 and CWE-346, no CVE listed) states that the default server listens on 127.0.0.1 without an API key, accepts every /v1/* request as the built-in owner, and never checks the Host header or refuses an unknown Origin. A web page that uses DNS rebinding can therefore read the memory store and write to it through the user's browser. The reporter's test on the audited 2.1.3 commit returned stored memories to a request with a foreign Host and Origin, and a page in Chrome, with DNS rebinding simulated by browser settings and a relay, stored and read memories. No deployment observation, exploitation or victim is published. The case is in scope because a page that is not authorised can read and write an agent's persistent memory. Requests accepted from any web page without identity are routed to Cn-5 and ungated writes to long-term agent memory to Cn-9, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; the DNS-rebinding entries there concern Ray and NVIDIA NemoClaw. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer-published report with a reporter's test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. API-key checking exists and returned 401 when a key was set, but the documented default has no key, so every request is treated as the owner. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-w2xq-8p5x-38wq): Summary; Reproduction, 'Counter-tests'
- **Reach:** Anyone. The victim only has to visit an attacker's web page while the default local server is running; no privileges are needed. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-w2xq-8p5x-38wq): Preconditions, item 2; CVSS section
- **Impact:** Data or action. A page in Chrome stored a memory and read back the stored timeline, including a private marker memory, without any credential. [Source](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-w2xq-8p5x-38wq): Reproduction, 'Browser-level proof' and its result
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [CaviraOSS/LongMemory repository security advisory GHSA-w2xq-8p5x-38wq — local HTTP server accepts any Host/Origin, enabling DNS rebinding to read and write all memories (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-w2xq-8p5x-38wq)
- [CaviraOSS/LongMemory release V2.1.4 — release notes listing the closed advisories (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/releases/tag/V2.1.4)
- [CaviraOSS/LongMemory repository security advisory GHSA-8whw-xm89-mxh8 — Preconditions section on the Docker and Compose key requirement (published 2026-12-22)](https://github.com/CaviraOSS/LongMemory/security/advisories/GHSA-8whw-xm89-mxh8)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
