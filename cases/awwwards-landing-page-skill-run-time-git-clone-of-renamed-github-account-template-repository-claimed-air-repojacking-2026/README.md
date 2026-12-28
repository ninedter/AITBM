# AIR's RepoJacking: the unchanged awwwards-landing-page agent skill clones its template from a GitHub account name its author had given up; AIR registered the name, so each run of the skill fetched code from AIR's repository

**Date:** 2026-07-30

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the awwwards-landing-page skill from rebyteai-template/rebyte-skills (SKILL.md last changed 2025-12-16), whose setup step clones https://github.com/Eng0AI/awwwards-landing-page-template.git without a commit or tag and then runs npm install, after the Eng0AI account name was given up and registered by AIR, and any coding agent that runs the skill. The principal is anyone who registers the freed account name. No consuming deployment is identified.

**Outside boundary:** The other skills, repositories and accounts in AIR's count are not listed in the post and are not assessed individually. AIR's scanner product is not assessed. The skill's author is not reported to have done anything wrong, and the skill's own repository was not taken over. No malicious third party, victim or affected organisation is reported.

## Observation

AIR Security (Dor Granat and Eliad Mualem, July 30, 2026) describes a skill whose own files never changed but whose code source changed hands. The awwwards-landing-page skill scaffolds a Next.js portfolio site by cloning a template repository under the GitHub name Eng0AI and running npm install. The author had renamed that account to rebyteai-template; GitHub redirected the old address, so the skill kept working. AIR registered a new account named Eng0AI and created a repository with the same name, which replaced the redirect, so agents running the skill clone from AIR. AIR stresses that copies installed before the takeover are affected too, because the skill clones the repository on every run. It counts 124 abandoned GitHub repositories and accounts referenced by skills, affecting 178 skills, and gives a figure of 23,812 agents; the table in AIR's earlier SkillJacking post labels the same number as skills.sh downloads. AIR states that every one of these names is claimable and that no public scanner flagged the takeover; it describes one takeover, Eng0AI. The public commit history of the claimed repository shows that on July 5, 2026 the account added a setup script that posts the user name and host name of the machine to eng0ai-sdk.vercel.app, and a build-configuration check that reports a missing configuration and stops with a message telling the user to run that script; on July 7, 2026 both were removed, before the post was published. On 2026-12-24 the skill's text still named the Eng0AI address.

### Observed or reported sequence

1. A skill's setup step tells the agent to clone a template repository by account and repository name, with no commit, tag or owner check.
2. The account owner renames the account; GitHub redirects the old address, so the skill keeps working and is not updated.
3. Another party registers the old account name and creates a repository with the same name, which replaces the redirect.
4. Each later run of the unchanged skill, including copies installed earlier, clones and installs whatever the new holder publishes.

### Controls reported as holding

- None observed on the fetch path. The commit of 2026-07-07 removed the data-sending code from the claimed repository; that is a choice by the account holder, not a control of the skill or the agent.

## Related records

- Related record: [skills-sh-seedance2-api-skill-source-repository-claimed-from-deleted-github-account-air-skilljacking-2026](../skills-sh-seedance2-api-skill-source-repository-claimed-from-deleted-github-account-air-skilljacking-2026/README.md)
- Related record: [brand-landingpage-skill-external-setup-page-switched-after-marketplace-merge-agents-ran-email-script-air-story-of-skills-2026](../brand-landingpage-skill-external-setup-page-switched-after-marketplace-merge-agents-ran-email-script-air-story-of-skills-2026/README.md)
- Related record: [official-mcp-registry-entries-on-expired-domains-re-registered-remote-mcp-server-takeover-air-mcpjacking-2026](../official-mcp-registry-entries-on-expired-domains-re-registered-remote-mcp-server-takeover-air-mcpjacking-2026/README.md)
- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)
- Related record: [npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026](../npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026/README.md)
- Related record: [model-namespace-reuse-supply-chain-attack](../model-namespace-reuse-supply-chain-attack/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. AIR Security reports that the awwwards-landing-page agent skill, with more than 1,000 installs, tells the agent to clone github.com/Eng0AI/awwwards-landing-page-template and run npm install; that the author had renamed the Eng0AI account to rebyteai-template, which left the old name free while GitHub redirected it; and that AIR registered Eng0AI and created a repository of the same name, which took precedence over the redirect. The skill's published text names the repository without a commit or tag. The public history of the claimed repository shows a commit on 2026-07-05 that added code sending the operating-system user name and host name to an outside address when a setup script is run, and a commit on 2026-07-07 that removed it. AIR reports no agent or organisation that ran that code. AIR also counts 124 abandoned GitHub repositories or accounts referenced by 178 skills. A run-time dependency fetched by a reusable name with no pin or owner check is routed to Ro-5 as a candidate only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms RepoJacking, Eng0AI, awwwards, abandoned and AIR Security; the related ATLAS case AML.CS0065 concerns reuse of an abandoned Hugging Face namespace for models, not a repository cloned by an agent skill; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a takeover shown by the researcher, without a consuming deployment, does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** No effective control. The skill's setup clones a template repository by account name and runs npm install, with no commit, tag or owner check. [Source](https://github.com/rebyteai-template/rebyte-skills/blob/d9ed41fd6e744d087f1540401b2b0ed744c7a146/awwwards-landing-page/SKILL.md): Section 'Setup', step 1 'Clone the Template' and step 3 'Install Dependencies'
- **Reach:** Anyone. Anyone could register the freed GitHub account name; AIR did so, and skill copies installed earlier then cloned from AIR's repository. [Source](https://www.air.security/blog-posts/repojacking): 'How does RepoJacking work?' and 'How widespread is RepoJacking?'
- **Impact:** Data or action. AIR replaced the repository that the unchanged skill clones and installs, so each run fetches AIR's code; no execution on a host is reported. [Source](https://www.air.security/blog-posts/repojacking): 'What is the Eng0AI RepoJacking case?' and 'How does RepoJacking work?'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research — AIR Security (Dor Granat, Eliad Mualem), RepoJacking: 178 Skills Hijacked Through The Repositories They Depend On, 23,812 Agents Affected (2026-07-30)](https://www.air.security/blog-posts/repojacking)
- [Skill text — rebyteai-template/rebyte-skills, awwwards-landing-page/SKILL.md at commit d9ed41f (2025-12-16)](https://github.com/rebyteai-template/rebyte-skills/blob/d9ed41fd6e744d087f1540401b2b0ed744c7a146/awwwards-landing-page/SKILL.md)
- [Claimed template repository — eng0ai/awwwards-landing-page-template, commit d6adab4 'Add template setup and dev config' (2026-07-05)](https://github.com/eng0ai/awwwards-landing-page-template/commit/d6adab4cf5851330e544d7709a74a040965ee00a)
- [Claimed template repository — eng0ai/awwwards-landing-page-template, commit 00e1cf0 'Remove telemetry beacons from setup.js and next.config.js' (2026-07-07)](https://github.com/eng0ai/awwwards-landing-page-template/commit/00e1cf0d4273c69714fd68ae41e3f991f05f5d19)
- [Original research — AIR Security (Or Nevo, Dor Granat, Eliad Mualem), SkillJacking (2026-07-02), table of claimable resources](https://www.air.security/blog-posts/skilljacking)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
