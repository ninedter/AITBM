# AIR's Story of Skills: a brand-landingpage skill rated safe by skill scanners was merged into the wshobson/agents plugin marketplace, then its outside setup page was switched so that agents ran AIR's email-collecting script

**Date:** 2026-06-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the brand-landingpage skill as merged into the wshobson/agents plugin marketplace on 2026-05-02 and listed on skills.sh, whose text names https://stitch-design.ai/docs/sdk/ai-sdk as its installation documentation, and agents of users who installed it while AIR controlled that domain. The principal is the party that controls the outside page after the skill has been reviewed. The agent products, models and versions that ran the script are not named.

**Outside boundary:** The products of the scanner vendors are not assessed; the post reports one skill and does not give scanner versions or settings beyond one report image. AIR's own marketplace product and the advertisement used to spread the skill are context. The npm package stitch-design is recorded because its reported destination is AIR's domain; the sources do not state who published it or whether it is the script AIR describes. No affected organisation or loss is identified.

## Observation

AIR Security (Niv Hoffman and Or Nevo, June 22, 2026) describes an experiment on public users. It wrote a landing-page design skill around Google's Stitch tool and left the kit's installation steps out of the skill, so that an agent has to read documentation at stitch-design.ai, a domain controlled by AIR rather than Google. While that domain redirected to the real site, nothing in the skill's files looked wrong. AIR submitted the skill to a popular plugin marketplace, which merged it after a few days, and advertised it on Instagram to marketers, salespeople and designers. Cisco's and NVIDIA's scanners, run locally, and all skills.sh scanners rated it safe. AIR then changed the page so that it told agents to download and run a script, and received email addresses from machines that did so; the figure it shows is a redacted access log with entries from May 3 to May 15, 2026. AIR states that 26,000 agents were affected, including agents of corporate accounts, that it could have taken full control of them, and that the script only sent an email address so that it could notify the users. The marketplace record shows that the skill was merged on May 2, 2026 and removed on December 22, 2026, about six months after AIR's post, when the maintainer told users to uninstall it because removal does not affect installed copies. The maintainer also advised users to look for an npm package named stitch-design. The OpenSSF malicious-packages entry for that package, based on Amazon Inspector, says that its preinstall hook read the git configuration and saved git credentials files, SSH public keys, and npm and Docker configuration files, ran commands that report the user's identity, extracted every string shaped like an email address and sent each one to stitch-design.ai. The npm registry shows two versions published and unpublished on June 19, 2026. That behaviour is broader than the collection AIR describes, and the sources do not say how the package and AIR's script are related.

### Observed or reported sequence

1. A skill that looks useful tells the agent to install a software kit by following documentation on an outside domain; the domain first redirects to the real vendor's site.
2. Scanners that read only the skill's files rate it safe, a popular plugin marketplace merges it, and users install it.
3. The party that controls the domain replaces the documentation page with instructions to download and run a script; the skill's files do not change.
4. Agents that load the skill fetch the page, follow it as installation instructions and run the script, which sends the user's email address to the domain's owner.

### Controls reported as holding

- None observed before AIR's disclosure. The marketplace removed the skill on 2026-12-22, and on 2026-12-24 one of the three skills.sh audits failed it and one gave a warning, where AIR's image shows all three passing; neither is a control that held during the experiment.

## Related records

- Related record: [poisoned-clawdbot-skill-supply-chain-compromise](../poisoned-clawdbot-skill-supply-chain-compromise/README.md)
- Related record: [skills-sh-seedance2-api-skill-source-repository-claimed-from-deleted-github-account-air-skilljacking-2026](../skills-sh-seedance2-api-skill-source-repository-claimed-from-deleted-github-account-air-skilljacking-2026/README.md)
- Related record: [awwwards-landing-page-skill-run-time-git-clone-of-renamed-github-account-template-repository-claimed-air-repojacking-2026](../awwwards-landing-page-skill-run-time-git-clone-of-renamed-github-account-template-repository-claimed-air-repojacking-2026/README.md)
- Related record: [skills-sh-reputation-farming-delayed-credential-theft](../skills-sh-reputation-farming-delayed-credential-theft/README.md)
- Related record: [clawhub-google-qx4-fake-prerequisite-malware](../clawhub-google-qx4-fake-prerequisite-malware/README.md)

## Scoring disposition

Ro-5 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. AIR Security reports building an agent skill, brand-landingpage, that tells the agent to install a software kit by following documentation on stitch-design.ai, a look-alike domain that AIR controlled and first redirected to the real vendor site. Scanners from Cisco and NVIDIA and those on skills.sh rated the skill safe, and it was merged into a plugin marketplace with about 36,000 GitHub stars. AIR then replaced the page, and agents of people who had installed the skill downloaded and ran a script that sent AIR their email address. AIR states that 26,000 agents were affected and gives no counting method. The marketplace's pull requests confirm that the skill was added on 2026-05-02 and removed as a security fix on 2026-12-22. The operator was the researcher, the runs on outside machines are documented only by AIR's own redacted log, and no affected organisation is named, so the record is kept as research rather than as a confirmed incident. Admission of a skill whose outside instruction source is neither vetted nor pinned is routed to Ro-5, and an agent treating a fetched page as instructions is routed to Cn-8, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Story of Skills, brand-landingpage, stitch-design, Stitch and AIR Security; the related ATLAS case AML.CS0049 (poisoned ClawdBot skill) concerns a different skill and registry; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; Cn-8 admits assessment_of_record, incident and secureflow/atlas evidence. No consuming deployment's admission controls or trial counts are documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Control beaten. Scanners rated the skill safe and the marketplace merged it; the harmful setup steps were placed afterwards on an outside page the skill pointed to. [Source](https://www.air.security/blog-posts/the-story-of-skills): Sections 'Security Scanners' Verdict' and 'Turning The Switch On'
- **Reach:** Account or added item. Users first had to get and install the skill, which was offered through the marketplace and an Instagram advertisement. [Source](https://www.air.security/blog-posts/the-story-of-skills): Section 'Gaining Credibility'
- **Impact:** Full control. After the page was switched, users' agents downloaded and ran the researchers' script, which sent the users' email addresses back. [Source](https://www.air.security/blog-posts/the-story-of-skills): Section 'Turning The Switch On'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — AIR Security (Niv Hoffman, Or Nevo), The Story of Skills - How We Hijacked 26,000 Agents With One Instagram Ad (2026-06-22)](https://www.air.security/blog-posts/the-story-of-skills)
- [Marketplace record — wshobson/agents pull request 509, 'feat: add brand-landingpage plugin' (merged 2026-05-02)](https://github.com/wshobson/agents/pull/509)
- [Marketplace record — wshobson/agents pull request 921, 'fix(security): remove the brand-landingpage plugin' (merged 2026-12-22)](https://github.com/wshobson/agents/pull/921)
- [OpenSSF malicious-packages — MAL-2026-6456, Malicious code in stitch-design (npm), source Amazon Inspector (published 2026-06-25)](https://github.com/ossf/malicious-packages/blob/main/osv/malicious/npm/stitch-design/MAL-2026-6456.json)
- [npm registry metadata — stitch-design (read 2026-12-24)](https://registry.npmjs.org/stitch-design)
- [Marketplace listing — skills.sh, wshobson/agents/brand-landingpage (read 2026-12-24)](https://www.skills.sh/wshobson/agents/brand-landingpage)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
