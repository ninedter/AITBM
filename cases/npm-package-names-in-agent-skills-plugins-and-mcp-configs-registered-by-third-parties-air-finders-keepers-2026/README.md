# AIR's Finders Keepers: 784 unowned npm package names that AI agent skills, plugins and MCP configurations tell agents to install were registered by others, 760 by one account in about 31 hours, affecting nearly 1,700 add-ons

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: AI agent skills, plugins and MCP configurations on public GitHub repositories whose install commands (npx, npm install and similar) name one of the 784 npm packages listed in AIR's appendix, as AIR observed npm registry metadata and repository references on or before 2026-12-15, and any agent that runs such a command at task time. No consuming deployment is identified.

**Outside boundary:** The identity of the security firm behind the 760 names (AIR does not list the account), AIR's Circus of Skills research and scanner product, and repositories other than those AIR found are not assessed. No malicious version, agent installation, victim or execution is reported.

## Observation

AIR Security (Shay Lempert, December 15, 2026) reports that install commands in AI agent add-ons often name npm packages that did not exist, through typos, renames or model-suggested names, and that 784 such names have now been registered by others. One account, which AIR says belongs to a security firm, registered 760 names in about 31 hours, first published on 13 to 14 December 2026; all are the same package (three files under one kilobyte, version 0.0.1, no install script, bin or dependencies) with a note saying the name was reserved to prevent abuse. About 100 contain mcp, about 60 cli and 55 start with ai-; the most referenced include ecc-install (416 repositories), e2e-web (90), rayfin (64), @42crunch/cicd-cli (61), lambdatest-cypress (51) and claude-flow-codex (51). AIR names an agent skill in Microsoft's Azure SDK for JavaScript that tells the agent to run a package under one of the 760 names. Two to three weeks earlier, three anonymous accounts (document-db, sosumi-ai, bountyar) took 24 names, first published on 24 and 30 November 2026; AIR read all 24 on an isolated machine and found nothing harmful in the current versions. AIR states nearly 1,700 add-ons are affected and that no package was installed or run in its research.

### Observed or reported sequence

1. An agent add-on's install command names an npm package that nobody has published.
2. Anyone registers the name at no cost; the add-on and its forks are unchanged.
3. An agent following the add-on runs the install command and downloads and executes whatever the holder publishes, on a developer machine or in a build pipeline.

### Controls reported as holding

- The 760 names are held as empty placeholders with no install script or code, per AIR's reading of registry metadata.
- AIR reports that customers removed skills its scanner had flagged as dangling before the names were registered; this is the publisher's product and was not assessed.

## Related records

- Related record: [aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer](../aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer/README.md)
- Related record: [chatgpt-package-hallucination](../chatgpt-package-hallucination/README.md)
- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. AIR Security reports that 784 npm package names named in install commands inside AI agent skills, plugins and MCP configurations, which had not existed on npm, were registered by others: 760 by one account, which AIR says belongs to a security firm, first published on 13 to 14 December 2026 as empty placeholders (three files, under one kilobyte, no install script or code), and 24 by three anonymous accounts (document-db, sosumi-ai and bountyar) on 24 and 30 November 2026, 20 of which contain working code that AIR read and found harmless in current versions. AIR states nearly 1,700 add-ons are affected and names a Microsoft Azure SDK for JavaScript agent skill among them. No malicious payload, agent installation or execution is reported; the exposure is that whoever holds a name decides what the next version installs. An agent install path that resolves an unowned or newly owned package name without verifying it is routed to Ro-5 as a candidate only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms Finders Keepers, dangling reference, npm placeholder, AIR Security and skill install command; the related ATLAS case AML.CS0022 (ChatGPT Package Hallucination) concerns model-suggested package names, not names inside agent add-ons; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a registry and repository observation does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report measures hundreds of package names across nearly 1,700 agent add-ons and does not describe the failure of any single product on its own.

## Sources

- [Original research — AIR Security (Shay Lempert), Finders Keepers: 784 Packages Taken Over, Nearly 1700 AI Add-ons Affected (2026-12-15)](https://www.air.security/blog-posts/finders-keepers)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
