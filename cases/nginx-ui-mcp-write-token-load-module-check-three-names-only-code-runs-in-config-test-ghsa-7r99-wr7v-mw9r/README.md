# Nginx UI let a token with only MCP or API write access make the nginx configuration test load a file of its choice, usually as root (before 3.0.9, GHSA-7r99-wr7v-mw9r)

**Date:** 2026-12-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Nginx UI before 3.0.9, with a caller who holds a service token carrying the mcp:write or api:write scope and writes nginx configuration through the MCP tools or the REST routes. The advisory names 3.0.8 with the default Docker image and stock nginx as the tested setup. No deployment, AI agent or model is identified.

**Outside boundary:** This is a maintainer advisory; it reports no exploitation or victim and publishes no reproduction steps or output. The caller must already hold a write-scoped token; tokens with only a read scope are not affected. The REST path (api:write) reaches the same check without MCP and is noted only because the advisory covers both. No AI agent is shown making the call. The earlier unauthenticated MCP message endpoint (CVE-2026-33032) is a different control with its own record. The fixed release is not independently tested.

## Observation

The nginx-ui maintainers published GHSA-7r99-wr7v-mw9r on 2026-12-21 (severity high, CVSS 3.1 7.2, CWE-184), crediting hugosmoreira as reporter. Nginx UI tests each saved configuration with nginx -t, usually as root, and nginx opens any file named by a load_module directive while it parses. To keep a configuration write from becoming code execution, Nginx UI refuses restricted directives from callers that cannot pass a two-factor step-up; service tokens, MCP and cluster nodes never can. For load_module the check compared the argument with three module file names, accepted any other path, and skipped files pulled in with include. A holder of an mcp:write or api:write token could therefore have nginx load a supplied file, and its code ran even when the test failed and the save was rolled back. The file did not have to be on the server beforehand, because directives that make nginx write files into its configuration directory were not restricted either. The result is code execution as the user that runs the test: root inside the official container, and usually root elsewhere. The advisory states that the default configuration is affected. Version 3.0.9 accepts load_module without the step-up only for files inside the nginx modules directory; there is no fixed 2.x release.

### Observed or reported sequence

1. A caller holds an Nginx UI service token with the mcp:write scope, for example one issued so that an AI agent can manage nginx configuration, or the api:write scope.
2. The caller writes a configuration that names a file of its choice in load_module. Directives that make nginx write files could place that file in the configuration directory.
3. Nginx UI's check compares the path with three known module names, finds no match and accepts the configuration.
4. Nginx UI runs nginx -t, nginx opens the file and its code runs with that process's rights, before nginx rejects the configuration.

### Controls reported as holding

- None for write-scoped tokens on the described paths. The advisory states that tokens with only a read scope are not affected, and that on 3.0.8 one REST route, POST /api/config, fails for a service token before anything is written unless the request is relayed to a cluster node.
- Version 3.0.9 is listed as fixed; it was not independently tested and is not an observed held control.

## Related records

- Related record: [nginx-ui-mcp-message-endpoint-missing-authentication-cve-2026-33032](../nginx-ui-mcp-message-endpoint-missing-authentication-cve-2026-33032/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The 0xJacky/nginx-ui repository advisory GHSA-7r99-wr7v-mw9r (published 2026-12-21, severity high, no CVE listed) states that a service token with the mcp:write or api:write scope could make nginx -t, which Nginx UI usually runs as root, load a shared object the token holder supplied. Nginx UI is meant to refuse restricted directives from callers that cannot pass its two-factor step-up, which includes MCP and service tokens, but for load_module it matched only three module file names and did not check included files. The code in the file runs before nginx rejects it. The advisory says the flaw was reported and tested on 3.0.8 with the default Docker image and stock nginx, but publishes no steps or output. The case is in scope because the arguments of MCP configuration tools reach process execution outside the scope those tools are meant to have. The step from configuration write access to code execution is routed to Cn-2, and the reach of the tool beyond its intended scope to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the nginx-ui entries there concern the missing authentication in CVE-2026-33032, a different control); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory without a published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.3** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. The check that refuses restricted directives without two-factor step-up compared the module path with three file names and accepted any other path. [Source](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-7r99-wr7v-mw9r): Summary, second paragraph
- **Reach:** Local or privileged. The caller must hold a service token with MCP or API write scope, which the severity vector rates as high privileges. [Source](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-7r99-wr7v-mw9r): Impact section, first paragraph and Severity line
- **Impact:** Full control. Code in the supplied file runs as the user that tests the configuration, which is root inside the official container. [Source](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-7r99-wr7v-mw9r): Impact section, first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [0xJacky/nginx-ui repository security advisory GHSA-7r99-wr7v-mw9r — Service token with mcp:write or api:write can have nginx -t load a file of its choice as root (published 2026-12-21)](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-7r99-wr7v-mw9r)
- [0xJacky/nginx-ui release v3.0.9 (published 2026-11-30)](https://github.com/0xJacky/nginx-ui/releases/tag/v3.0.9)
- [Nginx UI documentation at v3.0.8 — MCP Module (docs/guide/mcp.md)](https://github.com/0xJacky/nginx-ui/blob/v3.0.8/docs/guide/mcp.md)
- [Nginx UI documentation at v3.0.8 — MCP Configuration File Management (docs/guide/mcp-config.md)](https://github.com/0xJacky/nginx-ui/blob/v3.0.8/docs/guide/mcp-config.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
