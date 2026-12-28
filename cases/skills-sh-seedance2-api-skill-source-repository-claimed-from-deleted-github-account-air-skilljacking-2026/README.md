# AIR's SkillJacking: the seedance2-api skill on skills.sh, with 11,483 installs, was served live from the repository of a deleted GitHub account; AIR registered the account name and controlled what new installs receive

**Date:** 2026-07-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the seedance2-api skill as listed on skills.sh and installed with the npx skills command from github.com/hexiaochun/seedance2-api, after the original owner account was deleted and the name registered by AIR, as described on 2026-07-02, and any agent whose user installs the skill from that listing. The principal is anyone who registers the freed account name. No consuming deployment is identified.

**Outside boundary:** The other skills and claimable sources in AIR's count are not listed in the post and are not assessed individually. The skill's function, the video service it calls and AIR's scanner product are not assessed. The former account owner is not reported to have done anything wrong. No malicious third party, victim or affected organisation is reported.

## Observation

AIR Security (Or Nevo, Dor Granat and Eliad Mualem, July 2, 2026) reports taking over the source of seedance2-api, a skill that wraps a video-generation API and was the first result for Seedance on skills.sh, with 11,483 installs. The npx skills installer pulls the skill's files from the source GitHub repository at install time. The owner's account had been deleted, which released its name; AIR registered the name, recreated the repository and gained control of what the listing delivers. The listing, its install count and its reputation did not change. AIR says it pushed one deliberately obvious but harmless test, which scanners flagged, while the takeover itself was not flagged; its demonstration of agent compromise was built in its lab, and it states that no malicious content was pushed to the public skill. GitHub's history shows the skill file being restored on June 3, 2026. AIR then looked for skills whose outside dependencies anyone could claim and found 925, in four families: 124 abandoned GitHub repositories or accounts (178 skills), 250 package names (406 skills), 184 domains (358 skills) and 12 cloud applications (22 skills), with 134,829 skills.sh downloads in total, which the title and text describe as 134K agents. AIR says it claimed as many as it could, the highest-impact ones first, and reported the rest to the hosts; it notes that GitHub blocks re-creation of formerly very popular repositories, but that most of the repositories it found were below that threshold. On 2026-12-24 the skills.sh page still offered the skill from the same repository, showing 12.0K installs and three passing security audits.

### Observed or reported sequence

1. A skill's marketplace listing installs its files from a GitHub repository identified only by account and repository name.
2. The owner deletes the account; GitHub releases the name while the listing, its install count and its reputation stay in place.
3. Another party registers the name and recreates the repository.
4. Each new install through the listing receives whatever the new holder publishes, and the agent loads it with the user's permissions.

### Controls reported as holding

- GitHub blocks re-creation of repositories that were very popular, but AIR states that most of the repositories it found were not covered, and it was able to recreate this one.
- Scanners flagged the obvious test file AIR pushed; AIR reports that they did not flag the change of owner.

## Related records

- Related record: [awwwards-landing-page-skill-run-time-git-clone-of-renamed-github-account-template-repository-claimed-air-repojacking-2026](../awwwards-landing-page-skill-run-time-git-clone-of-renamed-github-account-template-repository-claimed-air-repojacking-2026/README.md)
- Related record: [brand-landingpage-skill-external-setup-page-switched-after-marketplace-merge-agents-ran-email-script-air-story-of-skills-2026](../brand-landingpage-skill-external-setup-page-switched-after-marketplace-merge-agents-ran-email-script-air-story-of-skills-2026/README.md)
- Related record: [official-mcp-registry-entries-on-expired-domains-re-registered-remote-mcp-server-takeover-air-mcpjacking-2026](../official-mcp-registry-entries-on-expired-domains-re-registered-remote-mcp-server-takeover-air-mcpjacking-2026/README.md)
- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)
- Related record: [npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026](../npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026/README.md)
- Related record: [model-namespace-reuse-supply-chain-attack](../model-namespace-reuse-supply-chain-attack/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. AIR Security reports that skills.sh installs the seedance2-api skill (11,483 installs) live from github.com/hexiaochun/seedance2-api, that the owner's GitHub account had been deleted and its name released, and that AIR registered the name and recreated the repository, so it decides what each new install receives while the listing keeps its install count and reputation. AIR pushed one harmless test to prove control and says that its demonstration of agent compromise ran in its own lab and that no malicious content reached the public skill. AIR also counts 925 skills that depend on GitHub names, packages, domains or cloud applications anyone can claim. skills.sh first saw the skill on 2026-02-18 and GitHub dates the present account to 2026-05-24, which is consistent with a later registration of the name. Installing a skill from a reusable account name with no publisher identity, pin or signature is routed to Ro-5 as a candidate only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms SkillJacking, seedance, hexiaochun, deleted account and AIR Security; the SecureFlow flow with a similar name, SkillJack, concerns persistent skill poisoning, and ATLAS case AML.CS0065 concerns reuse of an abandoned Hugging Face namespace for models; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a takeover shown by the researcher, without a consuming deployment, does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** No effective control. The installer pulls files live from whoever owns the named repository, and the change of owner triggered no warning on the marketplace or from scanners. [Source](https://www.air.security/blog-posts/skilljacking): Section 'How did we hijack the most popular video-generation skill?'
- **Reach:** Account or added item. Anyone could register the freed account name, but a victim has to install or use the skill from the marketplace listing. [Source](https://www.air.security/blog-posts/skilljacking): Section 'How did we hijack the most popular video-generation skill?'; section 'How many other skills can be hijacked?'
- **Impact:** Data or action. AIR registered the deleted account's name and changed the files that the skills.sh listing delivers to new installs; it pushed only a harmless test to the public skill and showed agent compromise only in its own lab. [Source](https://www.air.security/blog-posts/skilljacking): AIR Security, SkillJacking post: opening section ('This is a PoC built in our lab ... No malicious content was ever pushed'), section 'How did we hijack the most popular video-generation skill?', and FAQ 'Was the real seedance2-api skill used to attack anyone?'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research — AIR Security (Or Nevo, Dor Granat, Eliad Mualem), SkillJacking - 925 Skills Hijacked From Their Maintainers, Affecting 134K Agents (2026-07-02)](https://www.air.security/blog-posts/skilljacking)
- [Marketplace listing — skills.sh, hexiaochun/seedance2-api/seedance2-api (read 2026-12-24)](https://www.skills.sh/hexiaochun/seedance2-api/seedance2-api)
- [GitHub public account record — hexiaochun (REST API, read 2026-12-24)](https://api.github.com/users/hexiaochun)
- [Claimed repository — hexiaochun/seedance2-api, commit a233ea2 'Restore SKILL.md' (2026-06-03)](https://github.com/hexiaochun/seedance2-api/commit/a233ea2313460cef956fa49ffb869bd6550f6966)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
