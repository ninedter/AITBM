# OpenAI-distributed render-deploy skill told agents that render-internal.com, a domain Render did not own, was Render's private network; Codex wrote it into generated apps, and a researcher sinkhole received token-bearing requests from real applications

**Date:** 2026-10-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the render-deploy agent skill with the render-internal.com guidance in references/service-types.md and references/configuration-guide.md, as published in render-oss/skills from commit d6231b6c (2026-01-27) until commit 5152e543 (2026-08-14) and as copied into openai/skills (skills/.curated) and openai/plugins; Codex using that skill to generate a two-service application for Render; and applications that carry the domain as an internal service address. The Codex version and model are not stated, and no affected application or operator is named.

**Outside boundary:** The other skills in the same repositories, Render's own private network and Render's platform security are not assessed. AIR's scanner products are not assessed. How each application that contacted the sinkhole came to use the domain is AIR's inference and is not documented per application. The content of the received requests, the validity and reach of the tokens, and any period in which another party could have held the domain are outside what the sources establish.

## Observation

AIR Security (Eliad Mualem and Dor Granat, October 14, 2026) reports that render-deploy, a skill that teaches agents to deploy applications on Render, told agents to reach Render's private services at [service-name].render-internal.com, gave JavaScript code with that address, and showed a database connection string on the same domain. AIR states that the domain is not Render's internal domain, appears in none of Render's documentation and was available to register. Asked to deploy two services that communicate internally using the skill, Codex wrote the domain as the default internal API address in the generated application code and as an environment-variable value in the deployment configuration. AIR then registered the domain and pointed it at a passive sinkhole that answered on every subdomain and port and recorded traffic. It reports that real services connected with live, token-bearing calls to what they took to be their own internal service; a redacted packet capture in the post shows HTTP requests to subdomains of render-internal.com, including a JSON POST to port 10000 with an Authorization header. The .com registry record for the domain, read on 2026-12-24, gives a registration date of 2026-06-10 and does not name the registrant. AIR disclosed the issue to OpenAI and Render. Render's commit 5152e543 of 2026-08-14 removes the domain from both reference files and tells users to take the internal hostname from the dashboard or a Blueprint service reference. The skill file was deleted from openai/plugins in commit 33bd952 on 2026-08-26, and AIR states that the domain was transferred to Render. On 2026-12-24 the curated copy in openai/skills, a repository whose README marks it as deprecated, still contained the domain in both reference files.

### Observed or reported sequence

1. A skill distributed in OpenAI's repositories presents an unregistered domain as Render's private network and supplies code that uses it.
2. A coding agent that follows the skill writes the domain into application code and deployment configuration as the address of an internal service.
3. Whoever registers the domain receives the deployed application's requests, including authorization tokens; in this case the domain was registered by the researchers.

## Related records

- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)
- Related record: [agent-instruction-files-agents-md-claude-md-reference-claimable-package-and-domain-names-instruction-rotsquatting-bloom-2026](../agent-instruction-files-agents-md-claude-md-reference-claimable-package-and-domain-names-instruction-rotsquatting-bloom-2026/README.md)
- Related record: [npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026](../npm-package-names-in-agent-skills-plugins-and-mcp-configs-registered-by-third-parties-air-finders-keepers-2026/README.md)
- Related record: [aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer](../aevo-trading-skill-unpinned-mcp-aevo-server-credential-stealer/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. AIR Security reports (2026-10-14) that the render-deploy agent skill, kept in Render's render-oss/skills repository and distributed in OpenAI's openai/skills and openai/plugins repositories, presented render-internal.com as the domain of Render's private network, although the domain did not belong to Render and was available to register. When AIR asked Codex to use the skill to deploy two services that talk to each other, Codex put the domain in both the generated application code and the deployment configuration. AIR then registered the domain, pointed it at a passive sinkhole and received token-bearing requests from applications it describes as real. Render removed the guidance on 2026-08-14, the Render plugin was removed from openai/plugins on 2026-08-26, and AIR states that the domain was transferred to Render. No malicious holder of the domain, misuse of a token or named affected organisation is reported, and AIR does not state how many applications connected, which Codex version or model it used, or how many times it ran the test. Admission of a skill that named a domain Render did not own is routed to Ro-5 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms render-internal, render-deploy, openai/skills, unowned domain, unregistered domain, dangling and sinkhole; that keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment; a researcher's sinkhole observation of unnamed applications does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Skipped or mostly failed. The skill says private-service traffic stays inside Render's network, yet it gave agents an address on a domain Render did not own. [Source](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/render-deploy/references/service-types.md): Section 'Private Services', 'Key Characteristics' and 'Accessing Private Services'
- **Reach:** Anyone. The domain was available for anyone to register, and whoever held it would receive requests from apps that used the address. [Source](https://www.air.security/blog-posts/render-openai): FAQ, 'What was the vulnerability in the Render skill?'; section 'Theory to Reality'
- **Impact:** Data or action. After the researchers registered the domain, real applications sent it live requests that carried access tokens. [Source](https://www.air.security/blog-posts/render-openai): Section 'Theory to Reality', paragraphs after the sinkhole description
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — AIR Security (Eliad Mualem, Dor Granat), OpenAI Sesame: Skill Vulnerability in OpenAI's Official Skill Made Production Apps Leak Tokens, Real Victims Found in the Wild (2026-10-14)](https://www.air.security/blog-posts/render-openai)
- [Vendor fix — render-oss/skills commit 5152e543, Update Guidence on Internal Addresses (#37), 2026-08-14](https://github.com/render-oss/skills/commit/5152e54384ba19e602aa14f16314cbe3938e6b67)
- [openai/skills at commit 49f948fa (head of main on 2026-12-24) — skills/.curated/render-deploy/references/service-types.md](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/render-deploy/references/service-types.md)
- [openai/skills at commit 49f948fa — skills/.curated/render-deploy/references/configuration-guide.md](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/render-deploy/references/configuration-guide.md)
- [openai/skills at commit 49f948fa — README.md with the deprecation notice](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/README.md)
- [openai/plugins — commit history of plugins/render/skills/render-deploy/references/service-types.md](https://github.com/openai/plugins/commits/main/plugins/render/skills/render-deploy/references/service-types.md)
- [Verisign .com registry (RDAP) record for render-internal.com, read 2026-12-24](https://rdap.verisign.com/com/v1/domain/render-internal.com)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
