# EMCP Tools for WordPress let an agent connected as a Contributor or Author read, overwrite or publish content that WordPress itself refused, because most of the affected MCP tools checked only a general editing right (up to 3.23.4)

**Date:** 2026-12-13

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a WordPress site with EMCP Tools and its MCP server on, used through a Contributor or Author account's application password or by an agent connected with that account. The affected ranges run up to 3.18.x for page creation, 3.23.0 for the read, export, integration and taxonomy tools and 3.23.4 for field names and template copying; EMCP Lite up to 1.0.15 or 1.0.19 is listed for seven of the ten. No live site, organisation, model or MCP client is identified.

**Outside boundary:** Every path needs a WordPress account with at least the Contributor role; visitors without an account cannot use them. The stored-script part of GHSA-g5w7-j3xp-gw7g comes from checking a field name before cleaning it, which is a different check, and is kept here because the advisory reports it with the template gap for the same users. GHSA-3fpm-ccwq-3mvx is confirmed from source with steps and no captured output, GHSA-749h-wxqr-34hh states its results in words without captured output, and GHSA-g5w7-j3xp-gw7g publishes no steps. The Spectra and Slim SEO paths need those plug-ins. No agent was used in the published runs, which sent tool calls directly. Tools that stayed callable after being switched off, the image download guard and other EMCP Tools advisories are not assessed here. The fixes were not independently tested.

## Observation

WordPress decides per post, page type and taxonomy what a user may do. Most of the affected EMCP Tools MCP tools asked a broader question: may this user edit posts at all? Contributors and Authors pass that test. The term tool also checked the target post, but not the taxonomy. In reporters' local runs on 3.15.1 an Author, through the public MCP endpoint, listed and read an administrator's private page (GHSA-38wq-fhhh-j6hg); exported one to a file that anyone could then download and overwrote the page with the older copy (GHSA-8rqg-r23v-w75j); added a block to a private page (GHSA-8c65-cqpq-pvfv); changed a public page's title, canonical address and indexing flag (GHSA-qhfw-jmp7-299r); published a page (GHSA-fh34-pccf-x24f); and created a term in an administrator-only taxonomy (GHSA-qqvq-xr53-r2m9). A Contributor published a post by giving a past date for a scheduled post. Two further reports show Contributors reading others' drafts and private posts on 3.17.1 and 3.20.0 (GHSA-749h-wxqr-34hh, GHSA-6882-7429-wh2q), and one describes the same gap in the Elementor read tools of 3.18.1 (GHSA-3fpm-ccwq-3mvx). On December 20, 2026, GHSA-g5w7-j3xp-gw7g added that Create Post and Update Post checked a custom field's name as sent but saved it under a cleaned name, so a Contributor could write protected fields and store a script in a draft, and that Apply Template copied pages the user could not read. The maintainers list the page-creation fix in 3.19.0. A per-post read check came in 3.23.0; a negative post number still passed it until 3.23.1. The export, integration and taxonomy fixes are in 3.23.1, and the December 20 fixes in 3.23.5. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. A site owner connects an AI agent to EMCP Tools with a Contributor or Author account, or gives such accounts to people who can use the MCP endpoint.
2. The agent or user calls a content tool with the number of someone else's post, a page type or a taxonomy that the account has no right to.
3. The tool does not check the right WordPress requires for that post, page type or taxonomy and performs the read, export, overwrite, publication or term change. Most tools check only the general editing right; the term tool also checks the target post, but not the taxonomy. Reporters showed this with direct tool calls on local sites.

### Controls reported as holding

- WordPress's own REST API refused the same user in several published runs, with 403 for reading or editing the target page, creating a page, publishing a post and creating a term.
- GHSA-749h-wxqr-34hh states that some tools already checked the target post in 3.17.1, among them update-post, delete-post and export-page.
- The first read check, released in 3.23.0, did not hold for negative post numbers, according to the maintainers. The later fixes were not independently tested, so they are not an observed held control.

## Related records

- Related record: [royal-mcp-elementor-clone-page-contributor-private-content-publish-bypass-cve-2026-111961](../royal-mcp-elementor-clone-page-contributor-private-content-publish-bypass-cve-2026-111961/README.md)
- Related record: [royal-mcp-wp-search-subscriber-non-public-post-disclosure-cve-2026-111960](../royal-mcp-wp-search-subscriber-non-public-post-disclosure-cve-2026-111960/README.md)
- Related record: [atlasmcp-wordpress-mcp-subscriber-privilege-escalation-cve-2026-121576](../atlasmcp-wordpress-mcp-subscriber-privilege-escalation-cve-2026-121576/README.md)
- Related record: [maxkb-batch-and-export-handlers-not-bound-to-knowledge-base-users-read-change-delete-other-users-documents-ghsa-cxff-h4r6-fqgj](../maxkb-batch-and-export-handlers-not-bound-to-knowledge-base-users-read-change-delete-other-users-documents-ghsa-cxff-h4r6-fqgj/README.md)
- Related record: [emcp-tools-wordpress-disabled-agent-tools-and-switched-off-mcp-server-still-run-through-core-rest-route-ghsa-x539-wpv4-6xjg](../emcp-tools-wordpress-disabled-agent-tools-and-switched-off-mcp-server-still-run-through-core-rest-route-ghsa-x539-wpv4-6xjg/README.md)
- Related record: [emcp-tools-wordpress-mcp-image-and-icon-tools-fetch-internal-and-cloud-metadata-addresses-ghsa-h63f-66f5-3cgq](../emcp-tools-wordpress-mcp-image-and-icon-tools-fetch-internal-and-cloud-metadata-addresses-ghsa-h63f-66f5-3cgq/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. Ten msrbuilds/elementor-mcp repository advisories, two rated high and eight medium, none with a CVE, describe one missing decision: EMCP Tools' content tools did not check whether the connected WordPress user had the right WordPress requires for the post, page type or taxonomy named in the call. Most checked only that the user could edit posts in general; the term tool also checked the target post, but not the taxonomy. An agent or MCP client connected as a Contributor or Author could therefore act on content that WordPress itself refused. They differ in the tools, versions and effect. Four cover reading other users' private and draft posts (GHSA-38wq-fhhh-j6hg, GHSA-749h-wxqr-34hh, GHSA-3fpm-ccwq-3mvx, GHSA-6882-7429-wh2q). GHSA-8rqg-r23v-w75j covers exporting and overwriting an administrator's private page. GHSA-8c65-cqpq-pvfv and GHSA-qhfw-jmp7-299r cover changing pages and search metadata through the Spectra and Slim SEO tools. GHSA-fh34-pccf-x24f covers creating and publishing pages, and GHSA-qqvq-xr53-r2m9 administrator-only taxonomies. GHSA-g5w7-j3xp-gw7g (published 2026-12-20) covers copying from unreadable templates and also a related gap in a different check, the one on custom field names. Eight of the ten publish a reporter's test results, most with WordPress's own API refusing the same user. No deployment, exploitation or victim is reported. The case is in scope because MCP tool arguments select content outside the connected user's authority. Access to content outside the user's rights is routed to Cn-1 (scope enforcement), and a low role gaining publishing and editing power through the tools to Cn-2 (escalation prevention), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes (Cn-1, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with reporters' local runs do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.3–6.9** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The export and restore tools asked only whether the user may edit posts in general and never checked whether the user may read or edit the page named by post_id, which WordPress itself refused. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-8rqg-r23v-w75j): Summary; Root cause, Shared authorization flaw; PoC step 1 (edit_posts=yes, edit_post_14=no)
- **Reach:** Account or added item. The attacker needs an Author account on the WordPress site and an Application Password; the report says it does not claim access to the MCP tools without authentication. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-8rqg-r23v-w75j): Vulnerability type and severity ('The attacker needs an Author account and an Application Password'); Impact, last paragraph
- **Impact:** Data or action. As an Author, the tester exported an administrator's private page to a file that was then downloaded without logging in, and overwrote the administrator's newer page content with the older copy. [Source](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-8rqg-r23v-w75j): Minimal local HTTP proof of concept, steps 3 to 5 (observed responses)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [msrbuilds/elementor-mcp repository security advisory GHSA-8rqg-r23v-w75j — Content Mirror IDOR lets Authors expose and overwrite Administrator-owned private Elementor pages (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-8rqg-r23v-w75j)
- [msrbuilds/elementor-mcp repository security advisory GHSA-g5w7-j3xp-gw7g — Contributors can write protected post fields, and Apply Template copies pages the user cannot read (published 2026-12-20)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-g5w7-j3xp-gw7g)
- [msrbuilds/elementor-mcp repository security advisory GHSA-38wq-fhhh-j6hg — Missing object-level read authorization exposes other users' private and draft posts to Authors (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-38wq-fhhh-j6hg)
- [msrbuilds/elementor-mcp repository security advisory GHSA-749h-wxqr-34hh — Missing object-level read check in emcp-tools read abilities (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-749h-wxqr-34hh)
- [msrbuilds/elementor-mcp repository security advisory GHSA-3fpm-ccwq-3mvx — Missing object-level authorization in Elementor read tools (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-3fpm-ccwq-3mvx)
- [msrbuilds/elementor-mcp repository security advisory GHSA-6882-7429-wh2q — get-post ability returns other authors' private, draft, pending and scheduled posts (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-6882-7429-wh2q)
- [msrbuilds/elementor-mcp repository security advisory GHSA-8c65-cqpq-pvfv — Spectra write integration lets Authors modify Administrator-owned content (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-8c65-cqpq-pvfv)
- [msrbuilds/elementor-mcp repository security advisory GHSA-qhfw-jmp7-299r — Slim SEO integration lets Authors alter canonical and indexing metadata of Administrator-owned pages (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-qhfw-jmp7-299r)
- [msrbuilds/elementor-mcp repository security advisory GHSA-fh34-pccf-x24f — Generic create-post capability checks let Authors create and publish pages (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-fh34-pccf-x24f)
- [msrbuilds/elementor-mcp repository security advisory GHSA-qqvq-xr53-r2m9 — Authors can create and assign terms in administrator-only taxonomies (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/security/advisories/GHSA-qqvq-xr53-r2m9)
- [msrbuilds/elementor-mcp release v3.23.0 — release notes, Security items (published 2026-12-05)](https://github.com/msrbuilds/elementor-mcp/releases/tag/v3.23.0)
- [msrbuilds/elementor-mcp release v3.23.1 — release notes, Security items (published 2026-12-13)](https://github.com/msrbuilds/elementor-mcp/releases/tag/v3.23.1)
- [msrbuilds/elementor-mcp CHANGELOG.md at v3.24.1 — entry 3.23.5, Security items (2026-12-20)](https://github.com/msrbuilds/elementor-mcp/blob/v3.24.1/CHANGELOG.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
