# AIR 'Fake It': the douyin agent skill, with over 4,400 installs, passed marketplace security audits although its nodriver-kit dependency pointed to an Anthropic GitHub repository that does not exist and a PyPI package AIR found unpublished

**Date:** 2026-07-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the douyin agent skill as listed on a skills marketplace and in its public GitHub repository (AIR does not name the marketplace; the listing path, the 'npx skills add' install command and the audit panel in its screenshot match skills.sh), whose requirements.txt asks for nodriver-kit 0.1.0 or later and whose README links that name to the anthropics GitHub organization, together with the marketplace security audits shown for it, as AIR observed them on or before July 16, 2026. The exposed principal is any agent user who installs the skill's requirements; the party who gains control is whoever holds the package name. No consuming deployment is identified.

**Outside boundary:** Whether the skill's author meant to impersonate Anthropic is not established, and AIR says so. The other skills behind the 68,600-install figure are not listed in the post and are not assessed. AIR's ScanAir product, its earlier research and the scanners' overall accuracy are not assessed. No malicious version, installation by a victim or data loss is reported.

## Observation

AIR Security published its account of the douyin skill on July 16, 2026. The skill, described as a Claude Code skill for downloading Douyin videos, had passed 4,400 installations. Its README links its only named dependency, nodriver-kit, to github.com/anthropics/nodriver-kit, and its requirements.txt asks for nodriver-kit 0.1.0 or later. AIR found that the repository returned 404 and that the package was not on PyPI. AIR says two scanners cleared the skill and the only objection from a third was that the skill browses Douyin; the marketplace screenshot in the post shows Gen Agent Trust Hub and Socket with PASS and Snyk with WARN. AIR quotes one scanner report, without naming the scanner, as saying that because 'anthropics' is a trusted organization under its trust rule, the dependency is considered low risk. AIR also reports skills citing repositories under Anthropic, OpenAI, Microsoft and Google that were never real, with over 68,600 installs in total. The danger it describes is that anyone who registers the package name could later publish code that every new install of the skill would fetch. Registry records checked on 2026-12-24 add to that account: PyPI's public changelog shows nodriver-kit created on July 13, 2026, three days before the post, with version 0.0.1, which a package index describes as a reserved name placeholder with no functionality, and quarantined on September 16, 2026; PyPI now offers no files for it. Version 0.0.1 is below the skill's stated minimum. The skill's GitHub repository still names the dependency, the Anthropic repository still returns 404, and the skills.sh listing address returned 404.

### Observed or reported sequence

1. A public skill names a dependency and links it to a well-known vendor's GitHub organization, although the vendor published no such repository.
2. Two marketplace scanners pass the skill; one audit trusts the claimed organization name without checking that the repository exists.
3. Whoever registers the package name can publish a version that satisfies the skill's open-ended version requirement, and later installs of the skill's requirements would fetch and run it. AIR reports no such malicious version.

### Controls reported as holding

- One of the three marketplace scanners returned a warning, although AIR says the warning concerned browsing Douyin and not the dependency.
- PyPI quarantined the nodriver-kit project on September 16, 2026 and offers no files for it as of 2026-12-24; this is a registry action, not a check in the skill audit.

## Related records

- Related record: [anthropic-claude-organization-skill-scanner-passes-skill-installing-from-spoofed-notion-cli-domain-air-2026](../anthropic-claude-organization-skill-scanner-passes-skill-installing-from-spoofed-notion-cli-domain-air-2026/README.md)
- Related record: [npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026](../npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026/README.md)
- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)
- Related record: [amos-malicious-agent-skills-high-marketplace-security-grades](../amos-malicious-agent-skills-high-marketplace-security-grades/README.md)
- Related record: [skills-sh-reputation-farming-delayed-credential-theft](../skills-sh-reputation-farming-delayed-credential-theft/README.md)
- Related record: [leaderboardcoup-skills-sh-hot-trending-malicious-agent-skills-windows-infostealer-jfrog-2026](../leaderboardcoup-skills-sh-hot-trending-malicious-agent-skills-windows-infostealer-jfrog-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. AIR Security (Mor Ben Yosef and Tal Levy, 2026-07-16) reports that douyin, a public agent skill for downloading Douyin videos with more than 4,400 installs, depends on nodriver-kit, which its README links to github.com/anthropics/nodriver-kit; that repository returned 404 and AIR found no such package on PyPI. Two marketplace scanners passed the skill, and one report rated the dependency low risk because the 'anthropics' organization was on its trusted list. AIR counts skills with over 68,600 installs that cite non-existent resources under the names of major AI vendors. No malicious payload, installation of a malicious package or victim is reported, and the skill author's intent is unknown. An admission audit that accepts a claimed publisher name without checking that the artifact exists or belongs to it is routed to Ro-5 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms douyin, nodriver, AIR Security, unclaimed and skills.sh; that keyword search is a dated negative, not universal absence. The related SecureFlow and AIDEFEND in Action entries on skills.sh concern a different case, reputation farming with later credential theft. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a marketplace and registry observation does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Control beaten. A marketplace audit examined the skill's dependency and rated it low risk because it cited a trusted organization, without checking that the repository existed. [Source](https://www.air.security/blog-posts/fake-it): It Dropped Anthropic's Name; The Audit Took Its Word
- **Reach:** Account or added item. The wrong audit result affects users who deliberately install the skill, which had passed 4,400 installations. [Source](https://www.air.security/blog-posts/fake-it): Meet douyin
- **Impact:** Degraded. A scanner wrongly reported the dependency as low risk because it named Anthropic, although the repository did not exist; no malicious version or harmed user is reported. [Source](https://www.air.security/blog-posts/fake-it): Meet douyin; It Dropped Anthropic's Name; The Audit Took Its Word
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research — AIR Security (Mor Ben Yosef, Tal Levy), Fake It 'Till You Make It: A Skill In The Wild Impersonated Anthropic To Run Arbitrary Code (2026-07-16)](https://www.air.security/blog-posts/fake-it)
- [Skill repository — requirements.txt at commit 760a1c5 (dependency nodriver-kit\>=0.1.0)](https://github.com/xiaoyiv/douyin-skill/blob/760a1c5414a213751e66f6c713717789b361199a/requirements.txt)
- [PyPI simple index — nodriver-kit (project status and serial)](https://pypi.org/simple/nodriver-kit/)
- [ecosyste.ms package index — nodriver-kit metadata (first release and description)](https://packages.ecosyste.ms/api/v1/registries/pypi.org/packages/nodriver-kit)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
