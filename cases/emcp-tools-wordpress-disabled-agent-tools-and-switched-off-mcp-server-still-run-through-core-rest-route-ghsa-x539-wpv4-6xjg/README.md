# EMCP Tools for WordPress kept running agent tools after the site owner disabled them (3.0.0 until 3.23.0) or switched its MCP server off (until 3.23.1), when they were called through WordPress's own REST route

**Date:** 2026-12-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a WordPress site with EMCP Tools 3.0.0 to 3.23.0, or EMCP Lite up to 1.0.15, on which the owner has switched the MCP server off or, before 3.23.0, disabled a tool. The caller holds an administrator application password. The demonstrated write also needs WordPress file editing to be allowed and the target path to be writable. No live site, organisation, model or MCP client is identified.

**Outside boundary:** The caller is already an administrator, so the case is about the owner's switches failing to withdraw remote tool execution, not about a low-privileged user gaining rights. The report states that it does not treat the write tool's documented behaviour as the flaw. The run used 3.15.1 and one tool; that other tools were reachable in the same way is stated from code. The advisory names stolen or retained credentials as the risk but reports no such case. A March 2026 issue about disabled tools still being offered on the MCP route itself was an earlier, separate gap. Permission checks inside the content tools and the image download guard are separate records. The fixes were not independently tested.

## Observation

EMCP Tools lets AI agents manage a WordPress site through MCP tools. Its settings let the owner disable single tools or turn off the MCP server. The maintainer advisory GHSA-x539-wpv4-6xjg (published 2026-12-13, severity high) states that both switches acted on lists and endpoints, not on execution. Every tool was registered with WordPress's Abilities API and marked as available over REST. The disable list then removed names from the MCP server's list only, and the server switch skipped only the MCP route. In the reporter's local run on 3.15.1, write-file was on the disabled list, and WordPress's core route still ran it. With the MCP server also off, a request to the MCP route returned 404, but the same administrator application password created a PHP file in the plug-ins folder through the core route, and an unauthenticated web request then ran that file. The maintainers' resolution states that 3.23.0 made a switched-off tool refuse every route, and that 3.23.1 makes the core route answer 403 for every EMCP tool while the server is off. EMCP Lite is listed as fixed in 1.0.16. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. A site owner disables the write-file tool, or turns off the EMCP MCP server, to stop remote tool use.
2. A caller who still holds an administrator application password sends the tool's name and arguments to WordPress's core Abilities route instead of the MCP route.
3. The tool runs because neither switch is checked at execution; in the reporter's local run it created a PHP file that an unauthenticated web request then executed.

### Controls reported as holding

- Turning the MCP server off did remove the MCP route: an initialization request returned 404 in the reporter's run. The core route stayed open.
- The advisory states that the tool's own checks still applied: the caller needed administrator rights, and the file guard kept paths inside the WordPress installation but allowed a new PHP file.
- The fixes in 3.23.0 and 3.23.1 were not independently tested, so they are not an observed held control.

## Related records

- Related record: [odysseus-disabled-mcp-tools-run-by-qualified-name-ghsa-c5c3-83q4-vqqj](../odysseus-disabled-mcp-tools-run-by-qualified-name-ghsa-c5c3-83q4-vqqj/README.md)
- Related record: [mcp-server-kubernetes-tool-restriction-settings-filter-tools-list-but-not-tools-call-cve-2026-46519](../mcp-server-kubernetes-tool-restriction-settings-filter-tools-list-but-not-tools-call-cve-2026-46519/README.md)
- Related record: [emcp-tools-wordpress-mcp-content-tools-check-general-editing-right-not-target-post-type-or-taxonomy-ghsa-8rqg-r23v-w75j](../emcp-tools-wordpress-mcp-content-tools-check-general-editing-right-not-target-post-type-or-taxonomy-ghsa-8rqg-r23v-w75j/README.md)
- Related record: [emcp-tools-wordpress-mcp-image-and-icon-tools-fetch-internal-and-cloud-metadata-addresses-ghsa-h63f-66f5-3cgq](../emcp-tools-wordpress-mcp-image-and-icon-tools-fetch-internal-and-cloud-metadata-addresses-ghsa-h63f-66f5-3cgq/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The msrbuilds/elementor-mcp repository advisory GHSA-x539-wpv4-6xjg (published 2026-12-13, severity high, no CVE listed) states that two switches meant to stop agent tools did not stop them. EMCP Tools registered every tool with WordPress's own Abilities API. The list of disabled tools only removed names from what the MCP server offered, and turning the MCP server off only skipped creating that server. A caller with an administrator application password could still call each tool through WordPress's core route. The advisory publishes a reporter's local run on version 3.15.1 in which the disabled write-file tool created a PHP file while the MCP server was off, and a web request then ran it. No deployment, exploitation or victim is reported. The case is in scope because the bypassed switches control whether agent tools can be executed, and because the defect sits on the MCP tool surface. Reaching tools outside the set that the owner allowed is routed to Cn-1 (scope enforcement), and invoking them through an alternate route to Cn-2 (escalation prevention), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's local run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The disabled-tool list and the server switch only filtered the MCP server's own route, and neither was consulted when WordPress's core REST route ran the tool. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-x539-wpv4-6xjg): GHSA-x539-wpv4-6xjg: Root cause and code path, items 3 to 9 and closing sentence
- **Reach:** Local or privileged. The caller must hold an administrator application password with the rights to manage options and edit files. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-x539-wpv4-6xjg): GHSA-x539-wpv4-6xjg: Product and affected versions, 'Required conditions'; Minimal local HTTP proof of concept
- **Impact:** Full control. In a local run the disabled tool wrote a PHP file into the plugins folder, and a web request then executed it. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-x539-wpv4-6xjg): GHSA-x539-wpv4-6xjg: Minimal local HTTP proof of concept, steps 5 and 6
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [msrbuilds/elementor-mcp repository security advisory GHSA-x539-wpv4-6xjg — Disabled tools and MCP kill switch bypass via WordPress Abilities REST enables PHP file write (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-x539-wpv4-6xjg)
- [msrbuilds/elementor-mcp release v3.23.0 — release notes, Security items (published 2026-12-05)](https://github.com/msrbuilds/elementor-mcp/releases/tag/v3.23.0)
- [msrbuilds/elementor-mcp release v3.23.1 — release notes, Security items (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/releases/tag/v3.23.1)
- [msrbuilds/elementor-mcp CHANGELOG.md at v3.24.1 — entry 1.7.4, Activate Abilities API for EMCP gate](https://github.com/msrbuilds/elementor-mcp/blob/v3.24.1/CHANGELOG.md)
- [msrbuilds/elementor-mcp issue 23 — Disabled tools still exposed via MCP API (2026-03-12)](https://github.com/msrbuilds/elementor-mcp/issues/23)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
