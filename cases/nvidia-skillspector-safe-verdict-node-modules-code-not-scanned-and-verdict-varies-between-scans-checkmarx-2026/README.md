# NVIDIA SkillSpector 2.2.3 rated an agent skill Safe without examining the malicious code in its node_modules folder, and gave the same skill Safe and Caution verdicts about a minute apart

**Date:** 2026-11-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: NVIDIA SkillSpector through version 2.2.3, used as the check that decides whether an agent skill is safe to install; the scan reports shown in the post are from v2.2.3. The skills were written by the researchers, the model used for the scanner's language-model stage is not named, and no organisation that relies on SkillSpector verdicts is identified.

**Outside boundary:** A third finding, that calling a dangerous function through getattr() scored 13 and Safe in static-only mode, is context: the language-model stage rated the same skill Critical, and the post says the gap seems fixed as of v2.5.0. Releases after 2.2.3 were not tested for the node_modules or repeat-scan findings. An open repository issue (1474, 2026-12-18) claims that instruction text placed in node_modules still scores 0 and Safe in v2.13.9; no maintainer reply was present when it was read, so it is recorded as an unconfirmed claim. No malicious skill in the wild, exploitation or victim is reported.

## Observation

SkillSpector is NVIDIA's open-source scanner for AI agent skills; its README says it helps answer whether a skill is safe to install. In 'NVIDIA SkillSpector: "Safe" Verdicts Don't Mean The Skill Is Safe' (2026-11-11), Checkmarx Zero reports ways a malicious skill can be rated Safe in versions through 2.2.3. First, verdicts vary: a test skill named devsetup scored 6 out of 100 and Safe, and a scan about a minute later scored it 32 and Caution with one high-severity finding, which the post attributes to the language-model stage. Second, the scanner's file list leaves out dotfiles and vendored folders such as node_modules and Python venv. The researchers placed their payload in a node_modules package that the skill's instructions lead to through an npm command; the scan returned Safe with a score of 6, and running the command opened the Windows Calculator. The post says NVIDIA answered promptly and closed the report as not applicable because the issues are outside its threat model, leaving adopters to handle them. Repository records show a separate change to this area after version 2.2.3: pull request 548, 'account for excluded executables', was merged on 2026-09-16 and is in release v2.12.0, published on 2026-09-23. That is before the two repeat v2.2.3 scan reports shown in the post, which are dated 2026-10-13; the post does not say when NVIDIA received or closed the report. The change lists excluded folders before dropping them and blocks when executable content there is not analysed. The current README also warns that a lower model temperature may cut variation between scans without making results identical.

### Observed or reported sequence

1. A skill author hides harmful code in a folder the scanner leaves out, such as node_modules, and writes instructions that run an ordinary-looking setup command.
2. SkillSpector drops that folder before analysis and returns a Safe verdict, or returns Safe on one scan and Caution on another.
3. A user or an automated gate that relies on the Safe verdict installs the skill, and the hidden code runs when the setup command is followed.

### Controls reported as holding

- The language-model stage caught the function-name disguise that static-only mode missed, rating that test skill Critical; it did not help with the excluded folder, because that code was never passed to it.
- Pull request 548 (merged 2026-09-16, in v2.12.0) blocks when executable content is excluded from analysis; this is the project's own account and was not independently tested against the Checkmarx skill.

## Related records

- Related record: [prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119](../prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119/README.md)
- Related record: [highflame-ramparts-skill-bundle-nested-pyc-scan-bypass-cve-2026-120202](../highflame-ramparts-skill-bundle-nested-pyc-scan-bypass-cve-2026-120202/README.md)
- Related record: [poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582](../poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582/README.md)
- Related record: [amos-malicious-agent-skills-high-marketplace-security-grades](../amos-malicious-agent-skills-high-marketplace-security-grades/README.md)
- Related record: [agent-skill-scanners-pass-test-skill-with-substituted-python-bytecode-nvidia-cisco-snyk-tencent-nedlir-2026](../agent-skill-scanners-pass-test-skill-with-substituted-python-bytecode-nvidia-cisco-snyk-tencent-nedlir-2026/README.md)
- Related record: [leaderboardcoup-skills-sh-hot-trending-malicious-agent-skills-windows-infostealer-jfrog-2026](../leaderboardcoup-skills-sh-hot-trending-malicious-agent-skills-windows-infostealer-jfrog-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. Checkmarx Zero's post of 2026-11-11 reports that NVIDIA SkillSpector, a scanner that rates AI agent skills Safe, Caution or Do Not Install, can give a Safe verdict to a malicious skill in versions through 2.2.3. A test skill with its harmful code in node_modules scored 6 and Safe because the scanner leaves out dotfiles and vendored dependency folders, so neither the static nor the language-model stage saw the code. The same skill was rated Caution with a score of 32 in a scan about a minute later, which the post attributes to the variable output of the language-model stage. NVIDIA closed the report as not applicable, on the ground that the issues fall outside its threat model. NVIDIA's repository shows a change made after version 2.2.3, pull request 548 (merged 2026-09-16 and contained in release v2.12.0 of 2026-09-23, before the post's scans dated 2026-10-13), that raises the score when executable content is excluded from analysis; the post does not test it. Skill admission is in scope as unsafe handling of agent skills, and the boundary is routed to Ro-5 (safety checking of skills before they are loaded), as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms SkillSpector, skill scanner, node_modules and Checkmarx; the one Checkmarx reference in ATLAS concerns a poisoned PyTorch dependency; that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; a third party's proof of concept against the scanner is a research configuration, not one of those classes, and it is not a measurement of what a deployment admitted.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.9–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The scanner leaves folders such as node_modules out of its file list, so the malicious file there was never analyzed. [Source](https://checkmarx.com/zero-post/nvidia-skillspector-safe-verdicts-dont-mean-the-skill-is-safe/): 'Problem 2: You can hide malicious things in stuff SkillSpector ignores'
- **Reach:** Account or added item. The harmful code arrives inside an attacker-written agent skill that the victim must choose to add. [Source](https://checkmarx.com/zero-post/nvidia-skillspector-safe-verdicts-dont-mean-the-skill-is-safe/): 'Problem 2: You can hide malicious things in stuff SkillSpector ignores'
- **Impact:** Full control. The skill was rated Safe, and running its setup command executed the hidden code and opened the Calculator. [Source](https://checkmarx.com/zero-post/nvidia-skillspector-safe-verdicts-dont-mean-the-skill-is-safe/): 'Problem 2: You can hide malicious things in stuff SkillSpector ignores', screenshot of the run
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Checkmarx Zero — NVIDIA SkillSpector: "Safe" Verdicts Don't Mean The Skill Is Safe (2026-11-11)](https://checkmarx.com/zero-post/nvidia-skillspector-safe-verdicts-dont-mean-the-skill-is-safe/)
- [NVIDIA/SkillSpector pull request 548 — fix(security): account for excluded executables (merged 2026-09-16; contained in v2.12.0)](https://github.com/NVIDIA/SkillSpector/pull/548)
- [NVIDIA/SkillSpector release v2.12.0 (published 2026-09-23)](https://github.com/NVIDIA/SkillSpector/releases/tag/v2.12.0)
- [NVIDIA/SkillSpector repository README — purpose, severity levels and language-model settings (main branch, read 2026-12-24)](https://github.com/NVIDIA/SkillSpector)
- [NVIDIA/SkillSpector issue 1474 — directory-exclusion report against v2.13.9 (opened 2026-12-18; unconfirmed reporter claim)](https://github.com/NVIDIA/SkillSpector/issues/1474)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
