# FastMCP's local dev apps host kept its MCP App bridge connected after the app frame navigated, so an external page reached by one link click could call the developer's local MCP tools

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a developer running the local fastmcp dev apps host (fastmcp 3.2.0 or fastmcp-slim 3.3.0b1 to before 3.4.16, or 4.0.0a1 to before 4.2.10; advisory; patched 3.4.16 and 4.2.10) to preview an MCP App whose rendered HTML contains an external link, connected to a local MCP server exposing tools or resources. The developer's machine, MCP servers and exposed tools are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's local reproduction using a synthetic victim server; no CVE identifier, deployment, exploitation or victim is stated. Production MCP servers deployed without fastmcp dev apps and MCP hosts other than fastmcp dev apps are stated as not affected. The advisory body's reporter-proposed CVSS of 6.5 differs from the maintainer severity field (3.1, low); this record carries the maintainer field. Versions 3.4.16, 4.2.10 and later are not assessed.

## Observation

Advisory GHSA-jqv4-p99g-86r2, published by the PrefectHQ/fastmcp maintainers on 2026-12-15 and crediting reporter yjhannis, states that the fastmcp dev apps /launch page (fastmcp_slim/fastmcp/cli/apps_dev.py) creates a PostMessageTransport(iframe.contentWindow, iframe.contentWindow) wired to an AppBridge with serverTools and serverResources over the host's authenticated /mcp client, that the transport in @modelcontextprotocol/ext-apps 1.0.1 checks only the event source and not the origin, that the iframe's window object survives navigation, that the load listener fires only once, and that the host's Content-Security-Policy sets frame-ancestors but no frame-src. In the reporter's Playwright reproduction on fastmcp 4.2.9, clicking an external link inside the rendered app loaded an attacker page on 127.0.0.2 into the same frame, which connected to the live bridge, called the victim server's private_secret tool and sent the secret to its own listener in 3 of 3 runs, against 0 of 3 without a click. The advisory lists the affected ranges above, classifies the flaw as CWE-346, publishes CVSS 3.1 3.1 in its severity field and states that 4.2.10 (pull request 7372) and 3.4.16 (pull request 7374) keep the app frame on the app's own page and disconnect the bridge if anything else loads in it.

### Observed or reported sequence

1. A developer previews an MCP App with fastmcp dev apps before 3.4.16 or 4.2.10; the host connects the app iframe to an AppBridge that forwards tool calls and resource reads to the local MCP server.
2. The rendered app contains an external link, and the developer clicks it; the external page loads in the same iframe, whose window object the bridge's transport still trusts.
3. The external page connects to the live bridge and calls the local server's tools or reads its resources, exfiltrating the output, per the reporter's reproduction.

### Controls reported as holding

- The startup-URL session cookie and Host, Origin and Sec-Fetch-Site enforcement kept external origins away from the /mcp proxy directly; they did not cover the bridge in the navigated frame, per the advisory.
- Without a click, the attacker listener received 0 of 3 hits in the reporter's control runs.
- Keeping the frame on the app's page and disconnecting the bridge on other loads in 3.4.16 and 4.2.10 is described by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347](../fastmcp-loopback-run-host-origin-check-off-dns-rebinding-tool-invocation-ghsa-8wrm-97hg-3347/README.md)
- Related record: [open-generative-ai-desktop-wan2gp-mcp-server-progress-label-dom-xss-local-file-exfiltration-cve-2026-147818](../open-generative-ai-desktop-wan2gp-mcp-server-progress-label-dom-xss-local-file-exfiltration-cve-2026-147818/README.md)

## Scoring disposition

Cn-5, Cn-8 remain unscored. Evidence classification: Advisory. The PrefectHQ/fastmcp maintainers' repository advisory GHSA-jqv4-p99g-86r2 (published 2026-12-15) states that in the local fastmcp dev apps host (fastmcp from 3.2.0 and fastmcp-slim from 3.3.0b1 before 3.4.16, and both from 4.0.0a1 before 4.2.10), the /launch page bound a single PostMessageTransport to the sandboxed app iframe's window and an AppBridge exposing the connected MCP server's tools and resources through the host's authenticated /mcp client, never tore it down on later navigation and set no frame-src restriction, so when a developer clicked a plain external link inside a rendered MCP App the external page loaded in the same frame could connect to the live bridge and call local MCP tools. The reporter's local browser reproduction, published in the advisory, shows an external page on a separate loopback address retrieving a per-run secret from a victim tool in 3 of 3 one-click runs and 0 of 3 no-click controls. The maintainers rate the severity low because only the local developer tool is affected and a click is required. No deployment observation, exploitation or victim is published. The case is in scope because the defect lets an unauthorized principal, an external web page, invoke MCP tools and read MCP resources through the MCP App bridge, and the untrusted content arrives inside a rendered MCP App. Unauthenticated tool invocation is routed to Cn-5, and untrusted content in the app frame gaining the bridge's authority to Cn-8, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-5, Cn-8) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with the reporter's local browser reproduction, together with fix releases, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The advisory says the app bridge was meant to serve only the sandboxed app page, but nothing checked which page was using it after the frame navigated, so an external page reached by one click called local tools. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-jqv4-p99g-86r2): GHSA-jqv4-p99g-86r2, Details / Root Cause (three coupled details) and Proof of concept
- **Reach:** Anyone. The developer only has to click an external link inside the previewed app. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-jqv4-p99g-86r2): GHSA-jqv4-p99g-86r2 (published 2026-12-15): Summary; Details, Root Cause items 1 to 3.
- **Impact:** Data or action. The outside page called a local tool, read a test secret and sent it to its own listener. [Source](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-jqv4-p99g-86r2): GHSA-jqv4-p99g-86r2: Proof of concept, steps 3 and 4.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PrefectHQ/fastmcp repository security advisory GHSA-jqv4-p99g-86r2 — fastmcp dev apps: AppBridge persists across iframe navigation, letting external pages call local MCP tools (published 2026-12-15)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-jqv4-p99g-86r2)
- [PrefectHQ/fastmcp pull request 7372 — apps dev: keep the app frame on its own page (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7372)
- [PrefectHQ/fastmcp pull request 7374 — [3.x] apps dev: keep the app frame on its own page (merged 2026-12-14)](https://github.com/PrefectHQ/fastmcp/pull/7374)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
