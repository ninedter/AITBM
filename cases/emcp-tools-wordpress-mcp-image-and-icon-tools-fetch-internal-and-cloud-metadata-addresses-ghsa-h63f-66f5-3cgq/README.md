# EMCP Tools for WordPress fetched any address given to its MCP image and icon tools, including internal and cloud metadata addresses, until version 2.0.0 added a destination check

**Date:** 2026-12-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a WordPress site with the plug-in up to 1.9.0, then named MCP Tools for Elementor, and Elementor active. The caller is an MCP client or agent connected with an account that holds the upload right; the advisory names the Editor role. The effect depends on what the web server can reach. No live site, organisation, cloud host, model or MCP client is identified.

**Outside boundary:** The advisory lists reproduction steps and expected observations but no captured request or response. It states that a response is saved, or attempted to be saved, as an image; no metadata or internal page is shown to have been returned to a caller. For the icon tool, it states that the reply is checked as an SVG after the request has already been made. A later gap, in which a redirect could still reach a link-local address until 3.14.1, and a TablePress URL import that did not refuse a redirect to a link-local address until 3.23.1, are separate fixes noted by the maintainers and are not assessed here. Other EMCP Tools advisories are separate records. The fix was read in source but not independently tested.

## Observation

EMCP Tools gives AI agents tools to add images and icons to a WordPress site. The maintainer advisory GHSA-h63f-66f5-3cgq (published 2026-12-13, severity high) states that sideload-image and upload-svg-icon cleaned the syntax of the address they were given and then passed it to WordPress's download_url function, with no check for private, loopback or link-local addresses. add-stock-image, which takes a search query, sent the address of a search result through the same download code. An account with the upload right could therefore make the web server request the cloud metadata address, a local admin page or another internal service. The advisory's steps use an MCP tool call to each of two tools; no captured output is published. The source at version 1.9.0 shows the direct call. A pull request of March 28, 2026 had proposed the same check and was closed unmerged. Version 2.0.0, released on June 3, 2026, sends both download paths through a guard that refuses private and reserved addresses. The maintainers add that until 3.14.1 the guard read only the first address a hostname published, and that every redirect hop has been checked since that version. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. An AI agent is connected to a WordPress site running the plug-in at 1.9.0 or earlier, with an account that may upload files.
2. The caller passes an internal address, such as a cloud metadata address, to sideload-image or upload-svg-icon.
3. The web server requests that address because only the syntax was checked; the advisory states that the reply is then handled as an image or icon file. This is the advisory's description, not a captured run.

### Controls reported as holding

- None observed. The advisory states that the icon tool's SVG checks run only after the request has been made. The guard added in 2.0.0 was not independently tested.

## Related records

- Related record: [brilliant-directories-mcp-image-dimensions-tool-ssrf-cve-2026-148510](../brilliant-directories-mcp-image-dimensions-tool-ssrf-cve-2026-148510/README.md)
- Related record: [pinepaper-mcp-server-url-import-tools-unchecked-internal-fetch-redirect-ssrf-cve-2026-137188](../pinepaper-mcp-server-url-import-tools-unchecked-internal-fetch-redirect-ssrf-cve-2026-137188/README.md)
- Related record: [web3-research-mcp-fetch-content-url-ssrf-private-hosts-cve-2026-148512](../web3-research-mcp-fetch-content-url-ssrf-private-hosts-cve-2026-148512/README.md)
- Related record: [emcp-tools-wordpress-disabled-agent-tools-and-switched-off-mcp-server-still-run-through-core-rest-route-ghsa-x539-wpv4-6xjg](../emcp-tools-wordpress-disabled-agent-tools-and-switched-off-mcp-server-still-run-through-core-rest-route-ghsa-x539-wpv4-6xjg/README.md)
- Related record: [emcp-tools-wordpress-mcp-content-tools-check-general-editing-right-not-target-post-type-or-taxonomy-ghsa-8rqg-r23v-w75j](../emcp-tools-wordpress-mcp-content-tools-check-general-editing-right-not-target-post-type-or-taxonomy-ghsa-8rqg-r23v-w75j/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The msrbuilds/elementor-mcp repository advisory GHSA-h63f-66f5-3cgq (published 2026-12-13, severity high, no CVE listed) states that three MCP tools, sideload-image, upload-svg-icon and add-stock-image, passed addresses to WordPress's download function after a syntax check only; in the 1.9.0 source the caller supplies the address to the first two, while add-stock-image takes it from a search result. A caller with the upload right could make the web server request internal, loopback or cloud metadata addresses. The advisory gives steps with MCP tool calls but no captured output, and reports no deployment, exploitation or victim. Version 2.0.0, released on June 3, 2026, added the guard, six months before the advisory was published. The case is in scope because the fetch target is an MCP tool argument chosen by a model or agent. The missing destination check is routed to Cn-1 (network scope), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no captured run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** No effective control. The image and icon tools checked only the syntax of a supplied address and had no filter for private, loopback or link-local destinations. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-h63f-66f5-3cgq): Description, first paragraph and items F-001 to F-003
- **Reach:** Account or added item. The caller needs a WordPress account with the upload right, which the advisory describes as the Editor role by default. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-h63f-66f5-3cgq): 'Steps to reproduce', step 2; 'Impact', first sentence
- **Impact:** Data or action. The advisory states that a caller can make the web server send requests to cloud metadata, local admin and internal network addresses. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-h63f-66f5-3cgq): 'Impact', first sentence and list
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [msrbuilds/elementor-mcp repository security advisory GHSA-h63f-66f5-3cgq — SSRF in sideload-image, upload-svg-icon, and add-stock-image (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-h63f-66f5-3cgq)
- [msrbuilds/elementor-mcp source at v1.9.0 — includes/abilities/class-stock-image-abilities.php](https://github.com/msrbuilds/elementor-mcp/blob/v1.9.0/includes/abilities/class-stock-image-abilities.php)
- [msrbuilds/elementor-mcp source at v1.9.0 — includes/abilities/class-svg-icon-abilities.php](https://github.com/msrbuilds/elementor-mcp/blob/v1.9.0/includes/abilities/class-svg-icon-abilities.php)
- [msrbuilds/elementor-mcp source at v2.0.0 — includes/class-url-guard.php](https://github.com/msrbuilds/elementor-mcp/blob/v2.0.0/includes/class-url-guard.php)
- [msrbuilds/elementor-mcp release v2.0.0 (published 2026-06-03)](https://github.com/msrbuilds/elementor-mcp/releases/tag/v2.0.0)
- [msrbuilds/elementor-mcp pull request 26 — patch SSRF, credential leak, permission gaps (opened 2026-03-28, closed unmerged)](https://github.com/msrbuilds/elementor-mcp/pull/26)
- [msrbuilds/elementor-mcp CHANGELOG.md at v3.24.1 — entries 3.14.1 and 3.23.1, Security items](https://github.com/msrbuilds/elementor-mcp/blob/v3.24.1/CHANGELOG.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
