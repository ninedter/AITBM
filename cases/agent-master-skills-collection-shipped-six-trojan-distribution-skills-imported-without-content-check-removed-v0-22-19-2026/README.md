# Agent Master Skills (formerly OpenClaw Master Skills): six skills that told agents and users to install trojans were imported with no check of their instructions and shipped for months until the maintainer removed them in v0.22.19

**Date:** 2026-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the public GitHub repository LeoYeAI/agent-master-skills (its earlier address, openclaw-master-skills, redirects to it) from May 5, 2026 until v0.22.19 on December 19, 2026, filled in bulk from an archive of OpenClaw skills. Its README tells users to install the whole collection through ClawHub or to copy single skills into the skills folders of agents such as Claude Code, Codex CLI and OpenClaw.

**Outside boundary:** The accounts that wrote the malicious skills, the hosts of their payloads and the upstream archive are not assessed. The payloads were not retrieved or analysed here. Agents and users that may have installed the skills are unknown. Similar fake-prerequisite skills on ClawHub are recorded separately.

## Observation

Agent Master Skills is a public GitHub collection of skills, instruction files that AI agents load and follow. On December 19, 2026 its maintainer released v0.22.19, removing six skills that an audit had confirmed as trojan distribution: three named lost-bitcoin, two named openclaw-backup and one named linkedin-job-application. Each claimed that a separate program was required first. For Windows they pointed to a password-protected archive to download and run; for macOS they pointed to a script on a paste site or gave an encoded command to paste into Terminal. The repository history shows that the LinkedIn skill arrived in a bulk import of 600 skills on May 5, 2026, the lost-bitcoin skills in a commit titled weekly update 2026-07-13, and the openclaw-backup skills in the update of July 20, 2026. A user had opened an issue titled 'MALWARE ALERT' about the LinkedIn skill on May 12, a week after its import. On October 20 the author of a skill scanner reported the three lost-bitcoin skills as copies of the ClawHavoc malware campaign and noted that the account hosting their archive no longer existed. The maintainer's commit says nothing in its release checks had looked for such instructions, and adds a scanner that blocks a release when it finds them and a list of blocked skills and publishers. No installation or victim is reported in these sources.

### Observed or reported sequence

1. Skills whose setup section demanded a separate download were taken into the collection by bulk imports in May and July 2026.
2. The import checked size and descriptive fields but not what the instructions told an agent or user to do.
3. The skills stayed available for copying into agents until December 19, 2026, although users had reported one on May 12 and three on October 20.

### Controls reported as holding

- No admission control stopped the six skills. The scanner and the blocklist were added in the commit that removed them and are later responses.
- The October report says the account hosting the archive used by the lost-bitcoin skills had already gone, so that link was dead. That is an outside circumstance, not a control of the collection.

## Related records

- Related record: [clawhub-google-qx4-fake-prerequisite-malware](../clawhub-google-qx4-fake-prerequisite-malware/README.md)
- Related record: [clawhub-tradingview-skill-cluw-infostealer-2026](../clawhub-tradingview-skill-cluw-infostealer-2026/README.md)
- Related record: [skills-sh-reputation-farming-delayed-credential-theft](../skills-sh-reputation-farming-delayed-credential-theft/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Confirmed incident. The maintainer of a public collection of more than 3,200 agent skills removed six skills on December 19, 2026, stating that an audit had confirmed they distributed trojans, and wrote that they had shipped for months because 'no check read SKILL.md for delivery instructions'. What is confirmed is that the collection distributed the malicious skills; no installation, execution or victim is reported. The case is in scope as unsafe handling of agent skills in the AI supply chain. Admission of third-party skills without checking what they instruct is routed to Ro-5 (verification of artifacts such as skills before they are loaded), as a candidate only. The import script published with the July 20, 2026 import checked file size, frontmatter, the presence of a name and the presence and length of a description, not publisher, integrity or instructions. No complete anchor is established for an AI system: the collection is a distribution point, not a system that loads skills, and no agent deployment that installed one of the six is documented. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms LeoYeAI, master-skills, lost-bitcoin and ClawHavoc. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.6–3.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** No effective control. The release adds a malware gate and blocklist together with the removal; the earlier import checks did not read what skill instructions told agents to do. [Source](https://github.com/LeoYeAI/agent-master-skills/commit/54326f48f652a2c541132fbe7403151a2b96bbc7): Commit title; scripts/collect.sh, run_gates
- **Reach:** Account or added item. A user or agent had to install the collection or copy one of these skills before its instructions could take effect. [Source](https://github.com/LeoYeAI/agent-master-skills/commit/54326f48f652a2c541132fbe7403151a2b96bbc7): CHANGELOG.md, entry [v0.22.19]
- **Impact:** Minor. The maintainer confirms that six skills telling agents and users to download and run trojans were shipped and then removed; no source reports that anyone ran the programs or lost data. [Source](https://github.com/LeoYeAI/agent-master-skills/commit/54326f48f652a2c541132fbe7403151a2b96bbc7): Commit 54326f48f652, CHANGELOG.md entry v0.22.19; issue 41 body; issue 58 body (release account gone, link dead)
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary record (maintainer) — LeoYeAI/agent-master-skills, commit 54326f48f652, security(v0.22.19): remove 6 malware-distribution skills; add malware gate + blocklist (2026-12-19)](https://github.com/LeoYeAI/agent-master-skills/commit/54326f48f652a2c541132fbe7403151a2b96bbc7)
- [First public report found — LeoYeAI/agent-master-skills, issue 41, MALWARE ALERT, on the linkedin-job-application skill (2026-05-12)](https://github.com/LeoYeAI/agent-master-skills/issues/41)
- [Independent report — antshkvr, LeoYeAI/agent-master-skills, issue 58, on the three lost-bitcoin skills (2026-10-20)](https://github.com/LeoYeAI/agent-master-skills/issues/58)
- [Import script as published with the July 20, 2026 import — scripts/collect.sh at commit e5199b56ae1f](https://github.com/LeoYeAI/agent-master-skills/blob/e5199b56ae1ff72e141586c17695563486c46702/scripts/collect.sh)
- [Repository history — commit fd6c8c403eba, v0.13.0 mass import that added linkedin-job-application (2026-05-05)](https://github.com/LeoYeAI/agent-master-skills/commit/fd6c8c403eba42b1bb765dd79ff2160d2a74eb4f)
- [Repository history — commit 207360ec01bc, v0.20.0 weekly update 2026-07-13 that added the three lost-bitcoin skills (committed 2026-07-20)](https://github.com/LeoYeAI/agent-master-skills/commit/207360ec01bccc12d66c5d7c873594d041ee67e7)
- [Repository history — commit e5199b56ae1f, v0.21.0 weekly update that added the two openclaw-backup skills (2026-07-20)](https://github.com/LeoYeAI/agent-master-skills/commit/e5199b56ae1ff72e141586c17695563486c46702)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
