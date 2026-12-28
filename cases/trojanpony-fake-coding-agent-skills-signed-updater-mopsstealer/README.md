# TrojanPony: fake 'improved' coding-agent skills and plugins side-load a Windows trojan, and a copy listed on skills.sh showed three passing scanner audits

**Date:** 2026-11-26

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: look-alike coding-agent skills and plugins (including ponytail-improved, agents-council and copies of andrej-karpathy-skills) first published by the GitHub account 0xwilliamortiz and later forked, which bundle a renamed signed Notepad++ updater and a malicious libcurl.dll that run when the add-on is installed or used on Windows, and their listing on the skills.sh marketplace as observed on 2026-11-26. One analysed Claude Code installation on an unidentified machine is reported; no consuming deployment with its admission controls is identified.

**Outside boundary:** The campaign's other waves that do not involve agent skills (AI desktop app lures, a fake GTA VI port, and developer repositories pushed with a stolen token), the trojan's later stages and command infrastructure beyond what bounds the case, star manipulation, attribution, and any user who installed a fake skill, which the post does not identify.

## Observation

AIR Security researchers reported on 2026-11-26 that an attacker has, since July 2026, published fake 'improved' copies of popular coding-agent skills and plugins. Between 26 July and 1 August the account 0xwilliamortiz published look-alikes such as ponytail-improved, agents-council and andrej-karpathy-skills. Installing or using them launches a renamed, validly signed Notepad++ updater that side-loads a malicious libcurl.dll, which adds Microsoft Defender exclusions and drops a trojan that abuse.ch tracks as MopsStealer; for example, ponytail-improved runs it in its install step and agents-council on every council call. The original account is gone but 413 skill copies remain, and AIR counts 487 public repositories carrying the kit across all waves. As of 26 November one malicious skill was still listed on skills.sh with three independent scanner audits, all marked PASS. AIR's post gives no infection count and identifies no user who installed a fake skill. A StepSecurity follow-up of December 2, 2026 re-checked an independent census of 500 forks and found all still live, 499 carrying the updater and malicious DLL, and 307 of their 339 owner accounts registered on July 8, 2026 within 100 minutes; it reports that skills.sh still listed 12 skills from 7 of the deleted account's repositories with 140 recorded CLI installs, that listings with failing audits stayed listed, and that the three summer loader hashes first reached VirusTotal on November 30 and December 1. A GitHub issue of August 19, 2026 in the legitimate ponytail project reports one analysed installation of the ponytail-improved 4.8.4 Claude Code plugin in which Microsoft Defender quarantined the DLL before it executed. Socket's analysis of December 7, 2026, of a Mops Stealer sample taken from a separate wave of fake software-download repositories, reports that the stealer plugin copies the entire %USERPROFILE%\.claude, .codex and .gemini folders along with browser, wallet and messaging data; StepSecurity's synthesis of December 8, 2026 links the TrojanPony skill wave to the same Mops bot across published analyses and advises treating AI coding tool configuration and API keys on an infected machine as stolen. Neither source shows that a machine infected through a fake skill downloaded that plugin or lost its agent folders.

### Observed or reported sequence

1. The attacker publishes a look-alike of a popular coding-agent skill or plugin that otherwise works like the original.
2. The add-on's install step or a routine script launches a renamed, validly signed Notepad++ updater bundled in its folder.
3. The updater loads a malicious libcurl.dll placed beside it, which adds Defender exclusions and then decrypts and runs a trojan.
4. The trojan persists as a fake RuntimeBroker.exe and pulls further modules, including a stealer, from its command server.

### Controls reported as holding

- The source describes no control that held. AIR reports that three independent scanner audits on skills.sh all passed one malicious skill and that none of the skills' DLL builds had been submitted to VirusTotal as of 26 November.
- A GitHub issue of August 19, 2026 reports that in one installation of ponytail-improved 4.8.4 analysed by its author, Microsoft Defender detected libcurl.dll and quarantined it before it executed; that is endpoint antivirus on one unidentified machine, not a skill admission control. StepSecurity reports that failing skills.sh audits did not remove the affected listings.

## Related records

- Related record: [amos-malicious-agent-skills-high-marketplace-security-grades](../amos-malicious-agent-skills-high-marketplace-security-grades/README.md)
- Related record: [skills-sh-reputation-farming-delayed-credential-theft](../skills-sh-reputation-farming-delayed-credential-theft/README.md)
- Related record: [clawhub-tradingview-skill-cluw-infostealer-2026](../clawhub-tradingview-skill-cluw-infostealer-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. AIR observed malicious copies of coding-agent skills and plugins, the step at which installing or using them runs the bundled executable, and a skills.sh listing whose three scanner audits passed; it reports no infection of a skill user, no infection count and no named consuming agent with its admission controls. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence for a consuming deployment, and a marketplace listing is not that evidence. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, fetched 2026-11-28); that title and keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Control beaten. The skills.sh marketplace showed three independent scanner audits for a malicious skill, and all three marked it as passing. [Source](https://www.air.security/blog-posts/trojanpony): Section 'Fake Skills, Signed Binaries', paragraphs after the folder listing and the skills.sh screenshot caption.
- **Reach:** Account or added item. A user must first install or use the attacker's look-alike skill or plugin. [Source](https://www.air.security/blog-posts/trojanpony): Sections 'The Attack Chain' and 'Fake Skills, Signed Binaries' (first paragraph and bullet list).
- **Impact:** Full control. Installing or using the add-on on Windows loads a malicious library that adds Defender exclusions and drops a trojan. [Source](https://www.air.security/blog-posts/trojanpony): Sections 'The Attack Chain' and 'Fake Skills, Signed Binaries' (first paragraph and bullet list).
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original research — AIR Security (Tal Levy, Shahar Levy, Ariel Shadkhan), TrojanPony: A Live Skills Malware Campaign spreading in the wild (2026-11-26)](https://www.air.security/blog-posts/trojanpony)
- [Follow-up research — StepSecurity (Owais Shaikh), TrojanPony: What 500 Surviving Fake Skill Forks Show (2026-12-02)](https://www.stepsecurity.io/blog/trojanpony-fake-ai-agent-skill-forks-analysis)
- [User security report — DietrichGebert/ponytail issue #735, Security: trojanized clone '0xwilliamortiz/ponytail-improved' distributed malware (opened 2026-08-19, closed 2026-10-05)](https://github.com/DietrichGebert/ponytail/issues/735)
- [Malware analysis — Socket (Brian Baskin), Over 3,500 GitHub Repositories Distribute Mops Stealer Through Fake Software Downloads (2026-12-07)](https://socket.dev/blog/github-mops-stealer)
- [Detection synthesis — StepSecurity (Owais Shaikh), Mops Stealer Wants Your ~/.claude Folder: How to Detect It on Developer Machines (2026-12-08)](https://www.stepsecurity.io/blog/mops-stealer-detection-claude-developer-machines)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
