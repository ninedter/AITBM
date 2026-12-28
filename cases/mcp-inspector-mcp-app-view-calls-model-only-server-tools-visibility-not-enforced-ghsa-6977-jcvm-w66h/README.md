# MCP Inspector let the view of an untrusted MCP App call server tools marked as callable by the model only, because the host never checked tool visibility

**Date:** 2026-12-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the MCP Inspector web client rendering an MCP App from a connected MCP server that also exposes tools whose _meta.ui.visibility excludes 'app', on @modelcontextprotocol/inspector up to 2.18.0 (patched 2.19.0) or on v1 0.20.0 to 1.0.8 (per maintainer issue 3263; fix described in the 1.0.9 release notes). The advisory's test used @modelcontextprotocol/ext-apps 2.1.0. The servers, apps and tools in real use are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's offline unit test; no CVE identifier, deployment, exploitation or victim is stated. The callable tools are those of the MCP server already connected in the Inspector. The two related AppBridge behaviours in @modelcontextprotocol/ext-apps (host capabilities not gating connect(), and connect() overwriting earlier handlers) are described by the maintainers as defects of that library reported upstream separately; the advisory names no fixed ext-apps version, and other hosts built on it are not assessed. The advisory body proposes a higher CVSS than the maintainers' severity field; this record carries the maintainer field. An app that navigates its frame to another site (GHSA-h9j8-vj8g-v3gg, GHSA-v2hc-926m-x3hr) is a separate record.

## Observation

GHSA-6977-jcvm-w66h, published by the MCP Inspector maintainers on 2026-12-11 and crediting reporter 95xp4qk8y5-code, states that createAppBridgeFactory built an AppBridge over the live MCP client and connected it to the sandboxed app frame without enforcing tool visibility, and that AppBridge.connect() installs a handler that forwards every tools/call from the frame to the server. A view could therefore call tools declared visibility ['model'] or [] by posting a JSON-RPC message, without user confirmation. The MCP Apps specification dated 2026-01-26 says a host must reject tools/call requests from apps for tools that do not include 'app' in visibility. The advisory's unit test, run offline against an in-memory server and without a sandbox or Inspector code, shows a simulated app view executing both kinds of tool, and also shows a second bridge with an empty capability set and an earlier blocking handler still executing the model-only tool. The advisory classifies the flaw as CWE-862 and CWE-863 and publishes CVSS 3.1 5.4 in its severity field. Maintainer issue 3244 describes the v2 fix: each app call is checked against the server's own fresh tool list and refused when the tool is hidden from apps or not listed. Issue 3263, opened later the same day, states that v1 from 0.20.0 to 1.0.8 had the same gap; release 1.0.9 describes the v1 fix.

### Observed or reported sequence

1. An MCP server exposes ordinary app tools together with tools marked for the model only, and supplies an MCP App that a person opens in the Inspector web client.
2. Script in the app view, which is untrusted or has been compromised, posts a tools/call request that names a model-only tool.
3. The Inspector's bridge forwards the request to the MCP server without checking the tool's visibility or asking the user, and the server runs the tool.

### Controls reported as holding

- None observed. The advisory's test shows that neither an omitted serverTools capability nor a blocking handler installed before connect() stopped the call.
- The visibility gate added in 2.19.0 and 1.0.9 is described and tested by the maintainers; it was not independently tested and is not an observed held control.

## Related records

- Related record: [mcp-inspector-mcp-app-navigates-own-sandbox-frame-attacker-page-receives-tool-results-ghsa-h9j8-vj8g-v3gg](../mcp-inspector-mcp-app-navigates-own-sandbox-frame-attacker-page-receives-tool-results-ghsa-h9j8-vj8g-v3gg/README.md)
- Related record: [fastmcp-dev-apps-appbridge-survives-iframe-navigation-external-page-calls-local-mcp-tools-ghsa-jqv4-p99g-86r2](../fastmcp-dev-apps-appbridge-survives-iframe-navigation-external-page-calls-local-mcp-tools-ghsa-jqv4-p99g-86r2/README.md)
- Related record: [mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj](../mcp-inspector-oauth-nat64-destination-guard-ghsa-v2gx-m79c-pvxj/README.md)
- Related record: [mcp-inspector-enterprise-managed-authorization-client-secret-follows-redirect-or-server-named-issuer-ghsa-29xf-gpc8-j9v3](../mcp-inspector-enterprise-managed-authorization-client-secret-follows-redirect-or-server-named-issuer-ghsa-29xf-gpc8-j9v3/README.md)

## Scoring disposition

Cn-2, Cn-1 remain unscored. Evidence classification: Advisory. The modelcontextprotocol/inspector repository advisory GHSA-6977-jcvm-w66h (published 2026-12-11, severity medium) states that the MCP Inspector web client connected an MCP App's sandboxed view to the MCP server through an AppBridge without checking tool visibility, so a view could call tools the server had marked for the model only. The MCP Apps specification requires a host to reject such calls. The advisory lists versions up to 2.18.0 as affected and 2.19.0 as patched; the maintainers' follow-up issue 3263 adds that v1 from 0.20.0 to 1.0.8 was affected in the same way, and the 1.0.9 release notes describe the v1 fix. The advisory publishes a unit test with an in-memory server in which a simulated app view, connected through the ext-apps AppBridge without a sandbox or Inspector code, executed a model-only tool and a tool with an empty visibility list. No deployment observation, exploitation or victim is published. The case is in scope because the missing check gates MCP tool execution for a principal that is not authorised to call the tool. Tool-permission bypass is routed to Cn-2, and enforcement of the declared tool permissions to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-2, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with the reporter's unit test does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. Tools can be marked as not callable by an app and the specification requires hosts to reject such calls, but the Inspector forwarded them unchecked. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h): Summary, and item 1 on visibility enforcement
- **Reach:** Account or added item. The user must open an untrusted or compromised app view supplied through an MCP server that is connected to the Inspector. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h): Summary, item 1; Security Impact
- **Impact:** Data or action. In the published test an app view ran a model-only tool and a tool with an empty visibility list without user confirmation. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h): Benign Defensive Unit Test Verification, Observed output
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/inspector repository security advisory GHSA-6977-jcvm-w66h — Untrusted MCP App sandboxed views can execute visibility: ["model"] server tools (published 2026-12-11)](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h)
- [modelcontextprotocol/inspector issue 3244 — Web MCP Apps host: reject app tools/call for tools not visible to apps (v2 half; opened 2026-12-11)](https://github.com/modelcontextprotocol/inspector/issues/3244)
- [modelcontextprotocol/inspector issue 3263 — v1: refuse MCP App tools/call for tools not visible to apps (opened 2026-12-11)](https://github.com/modelcontextprotocol/inspector/issues/3263)
- [modelcontextprotocol/inspector release 1.0.9 — v1.x security fixes (published 2026-12-11)](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.9)
- [MCP Apps specification 2026-01-26 (modelcontextprotocol/ext-apps, specification/2026-01-26/apps.mdx)](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
