# MCP Inspector kept sending tool results to an MCP App frame after the app had navigated it to an attacker's page, and on v2 also relayed that page's tool calls to the host

**Date:** 2026-11-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a person using the MCP Inspector web client to render an MCP App from a connected MCP server, on @modelcontextprotocol/inspector 2.0.0 to 2.13.0 with an app loaded on the default srcdoc path (patched 2.14.0), or on @modelcontextprotocol/inspector and @modelcontextprotocol/inspector-server 0.20.0 to 1.0.7 (patched 1.0.8). The MCP servers, apps and data shown in them are not identified.

**Outside boundary:** These are maintainer repository advisories with reporters' local runs on synthetic data; no CVE identifier, deployment, exploitation or victim is stated. For v2 the advisory lists as not affected the CLI and TUI, people who do not open the Apps tab, and apps that request a dedicated origin. For v1 the reporter states that code execution and token theft were not demonstrated. Calling server tools from an app that has not navigated away (GHSA-6977-jcvm-w66h) is a separate record. Versions 1.0.8, 2.14.0 and later are not assessed.

## Observation

GHSA-h9j8-vj8g-v3gg, published by the MCP Inspector maintainers on 2026-11-05 and crediting reporter CloneOfAlex, states that on the default srcdoc path an app could set location.href to another site and leave the frame, that the sandbox flags persisted so the new page still had origin null and still passed the check on the message source, and that the proxy kept relaying host messages to it with the target origin '*'. In the published test, with a policy of connect-src 'none', the attacker origin received data in the navigation URL and then a tool result, and the test host received a tools/call that the attacker page had posted. The maintainers' fix, pull request 2875, reports that the leak and the bridge takeover were reproduced in Chromium and Firefox before the change and were blocked after it. GHSA-v2hc-926m-x3hr, published 2026-12-05 and crediting reporter immanuwell, states that v1's sandbox_proxy.html had no navigation guard either and that the v2 fix had not been carried back; its script delivered a tool result to a page on another origin in 3 of 3 Chromium runs against the published 1.0.7 package. The advisories publish CVSS 3.1 scores of 6.1 (v2) and 4.7 (v1), classify the flaw as CWE-693 and CWE-940, and list 2.14.0 and 1.0.8 as patched.

### Observed or reported sequence

1. A person connects MCP Inspector to a malicious or compromised MCP server, or to a server whose app content has been compromised, and opens its MCP App in the Apps tab.
2. The app's script navigates its own frame to a page on another origin; the sandbox does not forbid a frame from navigating itself, and data can leave in the navigation URL.
3. The proxy keeps treating the frame as the app and delivers later host messages, including tool results, to the attacker's page.
4. On v2 only, the attacker's page also posts messages such as tools/call, and the proxy relays them to the host as if the app had sent them.

### Controls reported as holding

- On v1 the proxy's origin check rejected messages sent from the navigated page back to the host, per GHSA-v2hc-926m-x3hr, so only the host-to-app direction was exposed.
- The v2 advisory lists apps loaded on a dedicated origin as not affected.
- The frame policy and navigation detection in 2.14.0 and the own-origin relay in 1.0.8 are described and tested by the maintainers; they were not independently tested and are not observed held controls.

## Related records

- Related record: [fastmcp-dev-apps-appbridge-survives-iframe-navigation-external-page-calls-local-mcp-tools-ghsa-jqv4-p99g-86r2](../fastmcp-dev-apps-appbridge-survives-iframe-navigation-external-page-calls-local-mcp-tools-ghsa-jqv4-p99g-86r2/README.md)
- Related record: [mcp-inspector-mcp-app-view-calls-model-only-server-tools-visibility-not-enforced-ghsa-6977-jcvm-w66h](../mcp-inspector-mcp-app-view-calls-model-only-server-tools-visibility-not-enforced-ghsa-6977-jcvm-w66h/README.md)
- Related record: [mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj](../mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj/README.md)
- Related record: [mcp-inspector-enterprise-managed-authorization-client-secret-follows-redirect-or-server-named-issuer-ghsa-29xf-gpc8-j9v3](../mcp-inspector-enterprise-managed-authorization-client-secret-follows-redirect-or-server-named-issuer-ghsa-29xf-gpc8-j9v3/README.md)

## Scoring disposition

Cn-1, Cn-8 remain unscored. Evidence classification: Advisory. Two modelcontextprotocol/inspector repository advisories describe one failed boundary on two release lines. GHSA-h9j8-vj8g-v3gg (published 2026-11-05, severity medium) states that in MCP Inspector 2.0.0 to 2.13.0 an MCP App shown in the web client could navigate its own sandboxed frame to another origin, that the attacker's page kept the origin 'null' and still passed the proxy's source check, and that the proxy went on relaying host messages to it. GHSA-v2hc-926m-x3hr (published 2026-12-05, severity medium) states that the v1 line, 0.20.0 to 1.0.7, had the same unguarded host-to-app relay and had not received the v2 fix. Both advisories publish local browser runs with synthetic data: on v2 the attacker page received a tool result and its own tools/call message was relayed to the test host; on v1 the attacker page received a tool result in 3 of 3 Chromium runs, while v1's origin check blocked messages in the other direction. No deployment observation, exploitation or victim is published. The case is in scope because the navigation target is supplied by content from an untrusted MCP server and the application's network guard did not hold it; the v2 path on which an outside page could submit tool calls is also in scope. Data leaving the app's declared network scope is routed to Cn-1, and untrusted app content keeping the bridge's trust to Cn-8, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-8) admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with reporters' local browser runs do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The Inspector limited each app to declared domains, but nothing checked where the app's frame navigated, and the proxy kept sending host messages to the frame whatever page was in it. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-h9j8-vj8g-v3gg): GHSA-h9j8-vj8g-v3gg, Summary and Details (relay with targetOrigin "*"; code comment beside the relay; connectDomains allowlist)
- **Reach:** Account or added item. The user must connect to a malicious or compromised MCP server and render its app in the Apps tab. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-h9j8-vj8g-v3gg): Impact, Precondition item
- **Impact:** Data or action. In the test the attacker origin received a private tool result, and its tool call was relayed to the host as if the app sent it. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-h9j8-vj8g-v3gg): Details, list after 'Reproduced with the shipped clients/web/static/sandbox_proxy.html'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/inspector repository security advisory GHSA-h9j8-vj8g-v3gg — MCP App escapes its CSP by navigating its own frame (v2; published 2026-11-05)](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-h9j8-vj8g-v3gg)
- [modelcontextprotocol/inspector repository security advisory GHSA-v2hc-926m-x3hr — [v1] MCP App can navigate its sandbox frame to an attacker origin; the proxy keeps relaying host tool output (published 2026-12-05)](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2hc-926m-x3hr)
- [modelcontextprotocol/inspector pull request 2875 — fix(web): stop an MCP App navigating its sandbox frame elsewhere (v2 fix; opened 2026-11-04)](https://github.com/modelcontextprotocol/inspector/pull/2875)
- [modelcontextprotocol/inspector issue 2872 — maintainer analysis for GHSA-h9j8-vj8g-v3gg](https://github.com/modelcontextprotocol/inspector/issues/2872)
- [modelcontextprotocol/inspector pull request 3119 — fix(sandbox): relay host messages only to the proxy's own origin (v1 fix; merged 2026-12-04)](https://github.com/modelcontextprotocol/inspector/pull/3119)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
