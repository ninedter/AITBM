# Bloom Security's instruction rotsquatting scan: AGENTS.md, CLAUDE.md, GEMINI.md and editor rule files in 141 popular repositories tell coding agents to run or read 171 names nobody owned when checked

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: agent instruction files at standard paths in public GitHub repositories with at least 50 stars, as Bloom Security read them on the default branch on or before 2026-12-17, in the 141 repositories that reference one of the 171 names nobody owned when Bloom checked, and any coding agent (Codex, Cursor, Copilot, Claude Code, Gemini CLI and others) that loads those files and runs or reads what they name. No consuming deployment is identified.

**Outside boundary:** Names Bloom excluded after registries refused them, owner-controlled names, Bloom's product and the affected-entity list are context; the skill marketplace scan is a separate record. No download count, agent run, malicious registration, victim or execution is reported for this scan.

## Observation

Bloom Security (Golan Myers, December 17, 2026), continuing its Project Dibs series, reports reading the instruction files of 858,951 public repositories with at least 50 stars: 36,845 AGENTS.md files, 27,466 CLAUDE.md files, about 32,000 files under .claude and .cursor, 5,340 Copilot instruction files and smaller numbers for Gemini, Kiro and Windsurf, plus nested and imported files, 158,301 files in 54,279 repositories. From 21,639 command references and 35,476 links (18,033 distinct names) it found 141 repositories referencing at least one name anyone could register, 171 names in total; the post counts 20 repositories with more than 1,000 stars and five with more than 10,000, while the README of its linked list gives 13 and three. Of the names, 113 sit inside commands the agent is told to run and 58 are domains, hosted app names or GitHub Pages sites the agent is told to read or call, including API base URLs and documentation links. By cause, the post lists 35 binary names used as package names (for example npx tsgo in a 62,000-star project), 27 packages never published (including, in three files, MCP servers run with npx) and 65 names for code that ships inside the repository but is run by bare name; those three groups total 127, more than the 113 command names, which the post does not explain; the affected-file list Bloom links holds 24, 26 and 56 distinct names for the same groups, which fits the 113 total. It also describes a curl-to-bash install from a renamed GitHub account, an image from a private registry on an unregistered domain and two authorised API calls to hosted app names that no longer resolve. Bloom verified availability by hand without creating anything, held names on Docker Hub, npm and crates.io, disclosed to PyPI, RubyGems, GitHub, Open VSX and MSRC, and published the full list.

### Observed or reported sequence

1. A repository's AGENTS.md, CLAUDE.md or rule file tells the agent to run a command or consult a URL whose package, account or domain name nobody holds.
2. Someone registers the name and publishes something that behaves as the instruction expects.
3. An agent working in a checkout where the real tool is not installed follows the file, runs the command or reads the URL, and executes or trusts the new holder's content with the session's access.

### Controls reported as holding

- Bloom held the registerable names on Docker Hub, npm and crates.io with inert, clearly marked placeholders and disclosed the rest to the other registries without holding them.
- Bloom reports that PyPI refused four of the 16 names it tried and Docker Hub rejected one namespace; those were excluded from the counts.

## Related records

- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)
- Related record: [forever-customer-downloads-agents-md-malicious-npm-install-blocked](../forever-customer-downloads-agents-md-malicious-npm-install-blocked/README.md)

## Scoring disposition

Ro-5 and Cn-8 remain unscored. Evidence classification: Researcher-observed exposure. Bloom Security reports reading 158,301 agent instruction files (AGENTS.md, CLAUDE.md, GEMINI.md, .cursor and .claude rules and commands, Copilot instructions and others) in 54,279 of 858,951 public repositories with at least 50 stars, and finding 141 repositories that reference at least one name anyone could register when checked, 171 distinct names: 113 inside commands the file tells the agent to run (72 npm packages, 31 PyPI packages, five GitHub accounts and others) and 58 domains, hosted app names or GitHub Pages sites the file tells the agent to read or call. The post counts 20 repositories with more than 1,000 stars and five with more than 10,000; the README of its linked list gives 13 and three. Bloom checked names by hand on registry forms without creating anything, held names on Docker Hub, npm and crates.io and disclosed to the other registries. This is a static scan; no download, agent run, malicious registration or victim is reported. The boundary differs from Bloom's skill scan: instruction files are loaded unconditionally from the repository rather than installed as skills. A command in a loaded instruction file that fetches an unowned name is routed to Ro-5, and agent-trusted text served from an unowned domain to Cn-8, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms instruction rotsquatting, Bloom, AGENTS.md dangling reference and claimable name; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment and Cn-8 admits assessment_of_record, incident and secureflow/atlas; a static repository scan meets neither gate.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The scan counts instruction files in 141 public repositories that name unregistered packages or domains, and describes no single product's control failing.

## Sources

- [Original research — Bloom Security (Golan Myers), Instructed to Fail: 141 Popular Repositories Have Instructions Telling Your Agents to Run Things Nobody Owns (2026-12-17)](https://bloom.security/blog/instructed-to-fail)
- [Original research — Bloom Security, Project Dibs repository, folder instructed-to-fail: README and affected-instruction-files.csv, the list the post links (2026-12-17)](https://github.com/bloom-security/project-dibs/tree/main/instructed-to-fail)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
