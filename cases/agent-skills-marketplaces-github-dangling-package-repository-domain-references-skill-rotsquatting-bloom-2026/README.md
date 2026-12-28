# Bloom Security's skill rotsquatting scan: agent skills on five marketplaces and GitHub point agents at 2,692 package, repository, image and domain names anyone can register, and placeholders Bloom registered drew over 200,000 downloads in 48 hours

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: agent skills enumerated by Bloom Security from LobeHub, skills.sh, agentskill.sh, claudemarketplaces.com, SkillsMP and public GitHub repositories with at least 10 stars pushed since October 2025, whose instructions reference package, repository, image or domain names that anyone can register, as Bloom scanned them on or before 2026-12-15, and any coding agent that follows those instructions. No consuming deployment is identified.

**Outside boundary:** Owner-controlled missing references (2,707 names) are counted by Bloom but are not registerable by outsiders; Bloom's runtime monitoring statistics, its product and the affected-entity list are context. The repository instruction-file scan is a separate record. Press framing that attributes downloads to particular enterprises does not appear in the primary post and is not used. No malicious registration, victim or execution is reported.

## Observation

Bloom Security (Golan Myers, December 15, 2026), in the first post of its Project Dibs series, reports scanning skills from five public marketplaces and GitHub. Extracting every concrete reference an agent could act on (GitHub repositories, npm and PyPI packages, domains, raw GitHub files, GitHub Pages sites, CDN scripts, Docker images, Homebrew, crates, gems, Go modules, editor extensions, MCP server configs and others) and checking each against its registry, Bloom found 3,749 dangling references in 3,526 marketplace skills pointing at 1,610 distinct names, and in a separate pass 1,093,159 skills in 65,279 of 925,065 GitHub repositories. Combined, 10,185 skills carry a rotted reference to 5,377 distinct names; 5,183 skills point at one of 2,692 names anyone can register (440 GitHub account or repository names, 696 npm, 960 PyPI, 442 domains, 33 Docker Hub namespaces and others), present in 56 GitHub repositories above 1,000 stars and 11 above 10,000. The largest cluster is 337 skills installing from one deleted GitHub account, and 549 skills reference packages under an @anthropic npm scope held by an account with no apparent connection to Anthropic. Bloom attributes rotted references to deletion or renaming, private-registry names, model-invented names and local packages. It disclosed to Docker Hub, npm, crates.io, PyPI, RubyGems, GitHub, Open VSX and the VS Code Marketplace, held names with inert placeholders on Docker Hub, npm and crates.io, reports over 870 resources defensively claimed and over 200,000 installations of its placeholders in the first 48 hours, and published the full list of affected skills.

### Observed or reported sequence

1. A skill published to a marketplace or GitHub tells the agent to install a package, clone a repository or fetch from a domain whose name no longer exists or never existed.
2. Anyone registers that name and publishes content under it; the skill and its copies are unchanged.
3. An agent that loads the skill follows the instruction and installs or fetches the new holder's content with the developer's permissions.

### Controls reported as holding

- Bloom held registerable names with inert, clearly marked placeholders on Docker Hub, npm and crates.io and disclosed the rest to PyPI, RubyGems, GitHub, Open VSX and the VS Code Marketplace without holding them.
- Bloom states some claimed resources were already released to their rightful owners.

## Related records

- Related record: [agent-instruction-files-agents-md-claude-md-reference-claimable-package-and-domain-names-instruction-rotsquatting-bloom-2026](../agent-instruction-files-agents-md-claude-md-reference-claimable-package-and-domain-names-instruction-rotsquatting-bloom-2026/README.md)
- Related record: [npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026](../npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026/README.md)
- Related record: [aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer](../aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. Bloom Security reports a scan of agent skills (SKILL.md folders) from LobeHub, skills.sh, agentskill.sh, claudemarketplaces.com and SkillsMP, which found 3,749 dangling references in 3,526 skills pointing at 1,610 distinct names, and a separate pass over 1,093,159 skills found in 65,279 of 925,065 public GitHub repositories; combined, 10,185 skills carry a rotted reference to 5,377 distinct names, and 5,183 skills point at one of 2,692 names that anyone can register today (GitHub accounts, npm and PyPI packages, domains, Docker Hub namespaces and others), including 337 skills that install from one deleted GitHub account. Bloom disclosed to the registries, held registerable names with inert, marked placeholders on Docker Hub, npm and crates.io, and reports over 200,000 downloads of those placeholders in the first 48 hours. Bloom also reports, from its own runtime monitoring, that 6% of package install attempts it sees are for packages that do not exist. The post does not attribute the downloads to agents, identify an affected organisation, or report a malicious registration or execution. A skill install path that resolves an unowned name without verifying it is routed to Ro-5 as a candidate only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms rotsquatting, Project Dibs, Bloom, dangling reference and skill install command; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; an ecosystem scan with download counts does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The report counts dangling references across thousands of skills on five marketplaces and GitHub, and does not describe one product's failure on its own.

## Sources

- [Original research — Bloom Security (Golan Myers), Skill Rotsquatting: Your Agents Install It. Anyone Can Own It. (2026-12-15)](https://bloom.security/blog/skill-rotsquatting)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
