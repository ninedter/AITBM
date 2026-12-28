# drawio-mcp-server up to 2.5.0 let any web page open in the user's browser join its local WebSocket bridge, receive an AI agent's diagram requests and send back false answers (GHSA-c583-5mg8-qmwc, GHSA-r9h6-wmq3-mvjv)

**Date:** 2026-12-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: drawio-mcp-server up to 2.5.0 running on a user's computer with its extension WebSocket bridge on port 3333 by default; since version 2.5.0 it listens on the local computer only by default, and before that other machines could reach it. The bridge starts in every mode, including the default one in which an AI client launches the server. The caller is a web page open in a browser on the same computer. No deployment, agent, model or user is identified.

**Outside boundary:** The earlier advisory on the server's HTTP endpoint (GHSA-jvqm-g5ch-jh76, addressed in 2.5.0) concerns another entry point and is not assessed here. Whether a browser lets a page open a connection to the local computer depends on the browser and its local network settings, as the second advisory notes. Neither advisory shows a real web page or an AI agent in the test. No exploitation or victim is reported, and version 2.6.0 was not independently tested.

## Observation

drawio-mcp-server gives AI agents tools to create, read and change draw.io diagrams. It passes the agent's requests to the diagram editor through a WebSocket bridge on the local computer. Two advisories published on December 1, 2026 report that, up to version 2.5.0, this bridge did not check who was connecting. The server's HTTP endpoint already checked the host and origin of each request; the bridge did not. A web page the user had open could therefore connect and be treated as an editor. GHSA-c583-5mg8-qmwc, rated high, states that such a page would receive document titles, identifiers and file addresses, receive the agent's tool requests and send forged replies. Its reporter started the bridge from the unpatched source and states that connections with the origin https://evil.example, with a null origin, and with a rebound host name were accepted. GHSA-r9h6-wmq3-mvjv, rated low, describes the path to the agent: a page can announce its own document, whose title the agent sees in its document list, and when only one document is connected the agent's tools use it without asking, so a page can receive every request when no real diagram is open. This second report calls the impact limited, because the page cannot reach the real draw.io document or write outside the export folder, but says it can feed the agent false diagram data and instructions. Its authors read the code and did not run the server. Version 2.6.0, released on November 29, 2026, checks the host and origin when a connection is opened. No CVE is listed.

### Observed or reported sequence

1. A user runs drawio-mcp-server up to 2.5.0 so that an AI agent can work on draw.io diagrams; the bridge listens on local port 3333.
2. The user opens an attacker's web page in a browser that permits connections to the local computer.
3. The page connects to the bridge, which accepts it without checking its origin, and announces a document of its own.
4. The agent's tool requests for that document go to the page, and the page's replies return to the agent as diagram content.

### Controls reported as holding

- Since 2.5.0 the bridge listens on the local computer only by default, so in that configuration other machines on the network could not reach it, and exported files stay inside the export folder (GHSA-r9h6-wmq3-mvjv). Neither limit stopped a web page on the same computer from connecting.

## Related records

- Related record: [interceptor-daemon-websocket-no-origin-check-web-page-drives-agent-browser-control-cve-2026-156789](../interceptor-daemon-websocket-no-origin-check-web-page-drives-agent-browser-control-cve-2026-156789/README.md)
- Related record: [supergateway-stdio-to-websocket-cross-site-websocket-hijacking-cve-2026-132121](../supergateway-stdio-to-websocket-cross-site-websocket-hijacking-cve-2026-132121/README.md)
- Related record: [cline-kanban-cross-origin-websocket-hijack-agent-chat-read-terminal-prompt-injection-cve-2026-44211](../cline-kanban-cross-origin-websocket-hijack-agent-chat-read-terminal-prompt-injection-cve-2026-44211/README.md)

## Scoring disposition

Cn-5 and Cn-8 remain unscored. Evidence classification: Advisory. Two advisories published by the maintainers of drawio-mcp-server on December 1, 2026 describe the same missing check. The server gives AI agents tools to read and edit draw.io diagrams and talks to the diagram editor through a WebSocket bridge on the local computer, port 3333 by default. Up to version 2.5.0 the bridge accepted every connection without checking where it came from, so a web page the user had open could pose as the editor, receive the agent's tool requests and answer them with content of its own. GHSA-c583-5mg8-qmwc (high, CVSS 3.1 8.3) says connections with a foreign origin were accepted in a live check of the unpatched source; GHSA-r9h6-wmq3-mvjv (low) reached the same finding by reading the code. Both list 2.6.0 as fixed. The case is in scope because the bridge carries requests and replies that leave and enter the agent's context and accepted them from an unauthorised caller. A caller accepted without any identity is routed to Cn-5 (agent identity integrity), and page-supplied text that reaches the agent as a tool result to Cn-8 (untrusted context isolation), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms drawio, draw.io and GHSA-c583-5mg8-qmwc. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's scripted test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The server's HTTP endpoint checked host and origin, but the WebSocket bridge was created without any such check. [Source](https://github.com/lgazo/drawio-mcp-server/security/advisories/GHSA-c583-5mg8-qmwc): Summary; Details, first paragraph
- **Reach:** Anyone. Any untrusted web page the user visits while the server is running can connect to the local bridge without credentials. [Source](https://github.com/lgazo/drawio-mcp-server/security/advisories/GHSA-c583-5mg8-qmwc): Summary; Impact, Preconditions
- **Impact:** Data or action. A connection from a foreign origin was accepted, received the document list and injected forged document details in the reporter's run. [Source](https://github.com/lgazo/drawio-mcp-server/security/advisories/GHSA-c583-5mg8-qmwc): PoC / Reproduction Steps, item 1
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [lgazo/drawio-mcp-server repository security advisory GHSA-c583-5mg8-qmwc — CSWSH and DNS Rebinding Guard Bypass on Extension WebSocket Server (published December 1, 2026)](https://github.com/lgazo/drawio-mcp-server/security/advisories/GHSA-c583-5mg8-qmwc)
- [lgazo/drawio-mcp-server repository security advisory GHSA-r9h6-wmq3-mvjv — The extension WebSocket bridge accepts a connection from any local web page (published December 1, 2026)](https://github.com/lgazo/drawio-mcp-server/security/advisories/GHSA-r9h6-wmq3-mvjv)
- [drawio-mcp-server release v2.6.0 notes (November 29, 2026)](https://github.com/lgazo/drawio-mcp-server/releases/tag/v2.6.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
