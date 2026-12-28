# AI Maestro before 0.36.7: scanning a repository for agent skills could run JavaScript hidden in the header of a SKILL.md file (GHSA-g7qj-fhxp-6chc)

**Date:** 2026-12-09

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the AI Maestro server (npm package ai-maestro) before 0.36.7, with gray-matter 4.0.3, when its plugin builder scans a repository address for agent skills or its marketplace listing reads SKILL.md files of installed plugins. The principals are the author of the skill file and any caller of the scan route, which needs no login. No deployment, organisation or model is identified.

**Outside boundary:** The published test runs the parsing call directly in Node.js with a crafted file; a full request to a running AI Maestro server is described as a sequence of steps but no output of one is shown. No exploitation or victim is reported. The advisory on request fields in shell commands (GHSA-2vm8-3q4q-wqv3 and GHSA-m76v-9wgg-xhrh) is a separate record because a different control failed. The default behaviour of gray-matter in other products is not assessed. The fixed release was not independently tested.

## Observation

GHSA-g7qj-fhxp-6chc (published 2026-12-09, severity high) reports that AI Maestro's POST /api/plugin-builder/scan-repo route clones a repository named in the request, finds each SKILL.md file and parses its header with gray-matter. That library treats a header opened with ---js, ---javascript, ---coffee or ---coffeescript as program code and runs it to obtain the header values. AI Maestro did not switch this off, so opening an untrusted skill for inspection ran its author's code with the server's rights. The route has no login, and the server listens on all network interfaces by default. A second place, the marketplace skill listing, parsed the SKILL.md files of installed plugins the same way on each listing. The report was checked against version 0.35.54. The reporter ran the same parsing call with gray-matter 4.0.3: a crafted SKILL.md ran the id command and still returned an ordinary-looking name and description, a normal header ran nothing, and the suggested setting refused the crafted file. The maintainers' commit of 2026-07-20 for version 0.36.7 adds a wrapper that throws an error for these header types and uses it in both places; its message states that the crafted header ran under the old call and was blocked under the new one. No CVE is listed.

### Observed or reported sequence

1. A skill author publishes a repository whose SKILL.md header is marked as JavaScript instead of plain settings.
2. Someone, who need not log in, asks AI Maestro's plugin builder to scan that repository, or a plugin containing the file is already installed when the marketplace listing is opened.
3. The parser runs the header as code on the server and returns a normal-looking name and description, so the scan appears to succeed.

### Controls reported as holding

- In the reporter's test an ordinary header ran no code, and the suggested parser setting refused the crafted one.
- The maintainers state that the 0.36.7 wrapper blocked the crafted header in their own check; no independent test of the release was found.

## Related records

- Related record: [ai-maestro-agent-management-routes-put-request-fields-in-shell-commands-ghsa-2vm8-3q4q-wqv3-ghsa-m76v-9wgg-xhrh](../ai-maestro-agent-management-routes-put-request-fields-in-shell-commands-ghsa-2vm8-3q4q-wqv3-ghsa-m76v-9wgg-xhrh/README.md)
- Related record: [prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119](../prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119/README.md)
- Related record: [fastmcp-skill-generator-remote-tool-metadata-injects-instructions-and-shell-commands-into-skill-md-ghsa-j2vv-4fhq-qj77](../fastmcp-skill-generator-remote-tool-metadata-injects-instructions-and-shell-commands-into-skill-md-ghsa-j2vv-4fhq-qj77/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Advisory. The AI Maestro repository advisory GHSA-g7qj-fhxp-6chc (published 2026-12-09, severity high, no CVE) states that the plugin builder read the header (front matter) of SKILL.md files in cloned repositories with the gray-matter library, which by default runs a header marked as JavaScript or CoffeeScript as code. A scan that was meant to read a skill's name and description could therefore run the skill author's code on the server, and the scan route needs no login. The reporter shows the same library call running a harmless command from a crafted SKILL.md and not doing so for an ordinary header. The maintainers' commit of 2026-07-20 (version 0.36.7) makes the parser refuse such headers. The case is in library scope as unsafe handling of SKILL.md-style skill files. Code in an untrusted skill running while the skill is only being inspected is routed to Ro-5 (skills, plugins and extensions verified before load or execution), as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (AI Maestro, GHSA-g7qj-fhxp-6chc, gray-matter, front matter); that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; the published run is an outside reporter's test of the library call and the maintainers' note is a brief check of the fix; neither measures artifact admission, so no scored anchor is carried.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The advisory says a scan should only extract skill metadata, but AI Maestro never disabled the parser's code-running header formats, so nothing refused an executable header. [Source](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-g7qj-fhxp-6chc): Root cause; Reachability / trust boundary
- **Reach:** Anyone. The scan endpoint has no authentication, so anyone with HTTP access can use it; for internet-exposed instances the advisory gives a network vector without privileges. [Source](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-g7qj-fhxp-6chc): Reachability / trust boundary; Impact, second CVSS 3.1 vector
- **Impact:** Full control. In the reporter's test, the same parsing call ran a system command hidden in a crafted SKILL.md and still returned normal-looking metadata. [Source](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-g7qj-fhxp-6chc): Proof of concept, 'POSITIVE (vulnerable)'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [23blocks-OS/ai-maestro repository security advisory GHSA-g7qj-fhxp-6chc — Remote code execution via gray-matter JavaScript frontmatter evaluation in plugin builder repo scan (published 2026-12-09)](https://github.com/23blocks-OS/ai-maestro/security/advisories/GHSA-g7qj-fhxp-6chc)
- [23blocks-OS/ai-maestro commit 7e7d60c — fix(security): block RCE via gray-matter JS frontmatter (version 0.36.7, 2026-07-20)](https://github.com/23blocks-OS/ai-maestro/commit/7e7d60c8bea48bf574eb363d5dce7daead2582dd)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
