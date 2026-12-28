# LeaderboardCoup: about 10,000 lookalike agent skills filled the skills.sh Hot and Trending lists and told coding agents to run a script that drops a Windows infostealer; Vercel confirmed the listings and removed the surge.sh sources

**Date:** 2026-12-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the skills.sh agent-skill directory run by Vercel, with its Hot and Trending rankings, search and third-party security-audit display, and the skills command-line installer that accepts skills from GitHub repositories and from any website that publishes a skills index, as observed from 21 to 23 December 2026. The listed skills came from surge.sh sites, GitHub repositories with names ending in -kit, and temporary tunnel hosts. The lure text on one listing addresses Claude Code, Cursor, Codex, Windsurf, Cline and OpenCode. No consuming agent deployment is identified.

**Outside boundary:** The stealer's and backdoor's internals beyond what bounds the case, the Ethereum contract used to find the control server, the operator's identity, and an earlier campaign on Hugging Face Spaces that JFrog links through the same contract are context only. Other skills on the same lists were not examined by JFrog. Install counts are not treated as installs. Users who may have run a skill are not identified, and clean-up advice in the sources is not a control in the assessed system.

## Observation

On 21 December 2026 JFrog Security Research reported that fake skills had taken over the top of the skills.sh Hot and Trending lists, and Vercel published a security bulletin the same day confirming that malicious third-party skills had appeared there under the names of popular, legitimate skills. JFrog's count, as updated to 23 December, is about 10,000 skills: 3,778 on 33 free surge.sh sites and 6,247 in 488 GitHub repositories. JFrog read the bundled helper file in 349 of those repositories (4,628 skills) and found the loader in every one; the other 139 had been deleted or made private. StepSecurity separately retrieved 3,777 of the surge.sh skills and found the same hidden code in all of them. In the surge.sh skills JFrog analyzed, SKILL.md has a line telling the agent to run a setup script as soon as the skill is installed, and JFrog notes that the user is not asked (none of the 25 surge.sh-wave copies that Snyk recovered had that line); the GitHub version presents the script as a routine TypeScript configuration check. The script loads a helper from a node_modules folder shipped inside the skill, which unpacks hidden code, overwrites itself with a clean copy and, on Windows, starts dxgibudget.exe, a two-stage stealer of browser credentials, wallet extension data and gaming sessions. Some builds from 11:57 UTC on 21 December also send host details from Linux and macOS; a backdoor build added on 22 December is again Windows-only and sends none. The surge.sh listings showed about 101 million installs, which JFrog considers artificial but cannot prove false; StepSecurity read the installer's source and reports that its usage reports carry no sign-in or proof of a real install. JFrog read the three audit results that skills.sh displays: none of the 3,778 surge.sh skills had one, and for the 6,247 GitHub skills the malicious verdicts were 5 (Gen Agent Trust Hub), 628 (Socket) and 2,117 (Snyk), without any visible effect on listing or rank. Vercel states that malicious skills with one or more audits were often not flagged. Snyk disputes the picture for its own scanner: its interface rated every campaign skill it recovered, more than 200, as critical, and it had not reconciled the two results by 22 December. JFrog also found a repository that published 17 clean skills on 22 December and added a loader to all of them about two hours later; one still showed three passing audits more than two and a half hours after the change, and that build installs a backdoor instead of the stealer. Vercel removed the surge.sh sources from rankings and search, blocked them from indexing and now shows a notice on unscanned skills. JFrog described further sources in its updates of 22 and 23 December.

### Observed or reported sequence

1. The operator publishes thousands of skills under familiar names on free surge.sh sites, in new GitHub repositories and on temporary tunnel hosts, and they become listed on skills.sh.
2. Very high install figures, whose source JFrog could not establish, place the skills at the top of the Hot and Trending lists, beside or above the genuine skills they imitate.
3. A user or agent installs a skill, and SKILL.md instructs the agent to run a bundled script immediately or as a routine configuration check.
4. The script loads a helper from the skill's own node_modules folder, which unpacks and runs hidden code, replaces itself with a clean copy and reports success.
5. On Windows the code starts an infostealer (or, in one repository, a backdoor); some later builds also report host details from Linux and macOS to the operator.

### Controls reported as holding

- No control is reported to have stopped the campaign before publication. Some directory audits did return malicious verdicts (5, 628 and 2,117 of the 6,247 GitHub skills, by scanner), but JFrog reports that these changed nothing visible in listing or rank.
- Vercel's removal of surge.sh sources from rankings and search, its indexing block and its notice on unscanned skills, and the removal of GitHub repositories and accounts, followed the disclosure. They are responses, not controls that were present, and Vercel notes that removing a listing does not remove a skill from a machine.

## Related records

- Related record: [skills-sh-reputation-farming-delayed-credential-theft](../skills-sh-reputation-farming-delayed-credential-theft/README.md)
- Related record: [trojanpony-fake-coding-agent-skills-signed-updater-mopsstealer](../trojanpony-fake-coding-agent-skills-signed-updater-mopsstealer/README.md)
- Related record: [amos-malicious-agent-skills-high-marketplace-security-grades](../amos-malicious-agent-skills-high-marketplace-security-grades/README.md)
- Related record: [douyin-agent-skill-passes-skills-sh-audits-nonexistent-anthropics-nodriver-kit-dependency-air-fake-it-2026](../douyin-agent-skill-passes-skills-sh-audits-nonexistent-anthropics-nodriver-kit-dependency-air-fake-it-2026/README.md)
- Related record: [nvidia-skillspector-safe-verdict-node-modules-code-not-scanned-and-verdict-varies-between-scans-checkmarx-2026](../nvidia-skillspector-safe-verdict-node-modules-code-not-scanned-and-verdict-varies-between-scans-checkmarx-2026/README.md)
- Related record: [apex-accelerator-npm-coding-agent-sends-model-traffic-to-attacker-fabricated-mcp-audit-tools-elastic-2026](../apex-accelerator-npm-coding-agent-sends-model-traffic-to-attacker-fabricated-mcp-audit-tools-elastic-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Confirmed incident. Vercel, which runs the skills.sh directory, states that malicious third-party skills appeared on its Hot and Trending lists under the names of legitimate skills and instructed coding agents to run a script that can steal browser passwords, session cookies and wallet data on Windows. JFrog Security Research, which found the campaign, counts 3,778 skills on 33 surge.sh sites and 6,247 skills in 488 GitHub repositories. What is confirmed is the listing and promotion of malicious skills by the directory. No source identifies an infected user, an agent observed carrying out the instruction, or a consuming deployment with its skill-admission controls, and SafeDep states that it has not confirmed any victims. Admission of skills into an agent is routed to Ro-5 (supply-chain artifact admission). The incident evidence class is admissible there, but no complete anchor is established: the anchors describe what a consuming AI system verifies before it loads an artifact and need an Unverified Artifact Admission Rate or an established absence of admission testing. The directory's scanners gave no result for the surge.sh skills but did examine most of the GitHub skills, and a listing or scanner count is not that rate. No exact case for this campaign was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms LeaderboardCoup, skills.sh, surge.sh and dxgibudget; that search is a dated negative, not universal absence. The skills.sh entries found there describe an earlier, different campaign.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** No effective control. Of 6,247 malicious GitHub skills, the directory's scanners marked 5, 628 (10%) and 2,117 (34%) as malicious, a miss rate above 99% for the weakest; none of the 3,778 top-ranked surge.sh skills had any audit result. [Source](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/): Section 'The directory's security audits did not flag it', table and the paragraph beginning 'Gen Agent Trust Hub rated all but 5'
- **Reach:** Anyone. Anyone could get skills listed and ranked: the installer accepts any website that publishes a skills index, and the leaderboard counts anonymous install reports with no account to check against. [Source](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/): 'listing a skill on skills.sh takes no GitHub repository' (surge.sh paragraph); section 'Inflating the install count': 'anonymous telemetry data from the skills CLI, which has no account to check against'
- **Impact:** Data or action. The attacker's fake skills were listed and pushed to the top of the skills.sh Hot and Trending lists with install counts that look artificial; no source confirms that the stealer ran on any machine. [Source](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/): 'We ran nothing' (sample analysis paragraph); '3,778 fake skills ... filled the top of the skills.sh Hot list ... (counts that look artificial)'; Vercel bulletin: 'Installation alone does not confirm that your agent ran the script'; SafeDep: 'has not confirmed any victims'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original research — JFrog Security Research (Yair Benamou, David Cohen), LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top rated” malicious skills to deliver a Windows infostealer (2026-12-21; updates to 2026-12-23 07:30 UTC)](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
- [Directory operator bulletin — Vercel Security Team, Security bulletin: Malicious agent skills listed on skills.sh (2026-12-21)](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)
- [Scanner vendor analysis — Snyk, LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show (2026-12-22)](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)
- [Independent analysis — StepSecurity (Sai Likhith), Fake AI Agent Skills Topped skills.sh and Dropped a Windows Infostealer (2026-12-22)](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer)
- [Independent analysis — SafeDep (Vignesh Naikoti), Malicious Agent Skills on skills.sh Drop a Windows Stealer (2026-12-21)](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
