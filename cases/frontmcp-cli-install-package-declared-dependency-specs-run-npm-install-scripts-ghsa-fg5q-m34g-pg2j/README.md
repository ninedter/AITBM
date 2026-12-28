# The FrontMCP CLI's install command passed dependency sources named by an MCP app package straight to npm, so a package that looked prebuilt could make npm run an attacker's install scripts

**Date:** 2026-12-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the frontmcp command-line tool (npm package frontmcp), part of the FrontMCP framework for MCP servers, when a developer or CI job runs frontmcp install \<source\> on an MCP app package from npm, git or a local folder whose package.json or prebuilt *.manifest.json someone else wrote. Affected versions are 1.8.7 to before 1.15.6 for the package.json ranges and all versions before 1.15.5 for the manifest's native addons. The developer, package and machine are not identified.

**Outside boundary:** These are maintainer advisories with reproduction steps; no CVE, malicious package in circulation, exploitation or victim is stated. Both advisories describe as unchanged behaviour that a package without a prebuilt manifest is built in place and runs its own scripts, and that native addons the manifest lists run their install scripts, including, where there is no terminal, addons installed with only a notice and no confirmation; those are not the assessed defect. The earlier path traversal through the manifest's name field (CVE-2026-67534) is a separate record. Releases 1.15.4 to 1.15.6 were not independently tested.

## Observation

Two agentfront/frontmcp repository security advisories published on 2026-12-14 describe the same missing check in frontmcp install, each rated high. What they share is the control that failed: the command installs a package that may ship only a prebuilt bundle, yet it passed dependency specifications from that package to npm install without checking that they named registry versions, and npm runs install scripts by default. What differs is where the specification comes from. GHSA-fg5q-m34g-pg2j (CWE-20 and CWE-829) covers the ranges the package's package.json declares for the runtime packages FrontMCP installs, such as @frontmcp/sdk and reflect-metadata, used since 1.8.7; a range could be a URL, tarball, git source, npm alias or file path. It also notes a second route, a manifest whose bundle or name is a file npm reads, such as .npmrc. GHSA-rh85-mrgh-3hgh (CWE-88 and CWE-829) covers the manifest's dependencies.nativeAddons list, passed on without a prompt before 1.15.4; an entry starting with a hyphen was also read by npm as an option, for example another registry. In the reproduction steps, a package on frontmcp 1.15.5 that declares reflect-metadata as a file path, and one on 1.15.3 whose manifest lists a file path as a native addon, each lead npm to run a post-install script that creates a marker file. The advisories state that the code runs as the user who runs the install, on a developer machine or CI runner. Version 1.15.4 added a manifest schema and a confirmation for native addons, 1.15.5 refused path, URL, git and alias addon sources, and 1.15.6 replaces a declared range that is not a registry version or tag with the default one, except a file: range in a local-folder install whose target is inside that folder. Both reports credit the same reporter.

### Observed or reported sequence

1. An attacker prepares a FrontMCP app package that ships a prebuilt manifest, and names a URL, git source or path of their own as a runtime dependency range in package.json or as a native addon in the manifest.
2. A developer or CI job runs frontmcp install on that package by name, git URL or folder.
3. The CLI copies the prebuilt files and passes the attacker's dependency source to npm install without a proper check and, for native addons before 1.15.4, without a prompt.
4. npm fetches the named source and runs its install scripts with the rights of the user who started the install.

### Controls reported as holding

- None observed on the affected versions. The advisories state that 1.15.5 stops the native-addon package before anything is copied and that 1.15.6 replaces the declared range and creates no marker file; these are the maintainers' results and were not independently tested.
- As a workaround the advisories give running the install with npm scripts turned off (npm_config_ignore_scripts=true); no test of it is published.

## Related records

- Related record: [frontmcp-cli-install-manifest-name-path-traversal-home-file-overwrite-cve-2026-67534](../frontmcp-cli-install-manifest-name-path-traversal-home-file-overwrite-cve-2026-67534/README.md)
- Related record: [pluggedin-app-stdio-mcp-server-args-package-install-shell-injection-before-sandbox-cve-2026-137186](../pluggedin-app-stdio-mcp-server-args-package-install-shell-injection-before-sandbox-cve-2026-137186/README.md)
- Related record: [openclaw-skill-install-workspace-dotenv-homebrew-variables-redirect-dependency-installer-code-execution-cve-2026-150227](../openclaw-skill-install-workspace-dotenv-homebrew-variables-redirect-dependency-installer-code-execution-cve-2026-150227/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Advisory. Two agentfront/frontmcp repository security advisories published on 2026-12-14, each rated high with no CVE listed, state that frontmcp install passed dependency specifications written by the package author to npm install unchecked. In GHSA-fg5q-m34g-pg2j the source was the version ranges in the package's own package.json (frontmcp 1.8.7 to before 1.15.6); in GHSA-rh85-mrgh-3hgh it was the nativeAddons list in its prebuilt manifest (before 1.15.5; 1.15.4 already had a check, but an incomplete one). Either could name a URL, a git repository or a path instead of a registry version, and npm fetched it and ran its install scripts although the install otherwise only copied files. Each advisory publishes reproduction steps in which a crafted package creates a marker file, and states that the fixed release does not. No malicious package in circulation, exploitation or victim is reported. The record is in scope as an AI dependency and supply-chain issue because the command admits packaged MCP server applications from npm, git or a folder; the install is run by a person or a CI job, and no model step is shown on the path. Admission of an unverified dependency is routed to Ro-5, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; the reproductions cover one crafted package each and report no admission, verification or sandboxed-install rate, so no complete Ro-5 anchor is documented.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The manifest was already checked against a schema, but dependency ranges in the package's own package.json reached npm install without a check of their source. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-fg5q-m34g-pg2j): Summary; Details, paragraph after the list
- **Reach:** Account or added item. The attacker needs the user to install a package the attacker controls, by name, git address or folder. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-fg5q-m34g-pg2j): Impact section, last sentence
- **Impact:** Full control. In the reproduction npm installed the attacker's package and ran its post-install script, which created a marker file as the installing user. [Source](https://github.com/agentfront/frontmcp/security/advisories/GHSA-fg5q-m34g-pg2j): Reproduction, steps 1 to 4; Impact section
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [agentfront/frontmcp repository security advisory GHSA-fg5q-m34g-pg2j — frontmcp install passed a package's runtime dependency ranges to npm unchecked (published 2026-12-14)](https://github.com/agentfront/frontmcp/security/advisories/GHSA-fg5q-m34g-pg2j)
- [agentfront/frontmcp repository security advisory GHSA-rh85-mrgh-3hgh — frontmcp install passed untrusted manifest nativeAddons specs to npm install (published 2026-12-14)](https://github.com/agentfront/frontmcp/security/advisories/GHSA-rh85-mrgh-3hgh)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
