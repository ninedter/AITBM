# Thirty agent-skill security scanners, including products from NVIDIA, Cisco, Snyk, Tencent and Bitdefender, passed the same test skill although swapped Python bytecode in it ran a shell command on import

**Date:** 2026-10-30

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: agent-skill security scanners given one test skill (calculate-magic-circle) that contains clean Python sources and a substituted, unchecked-hash .pyc file for Python 3.10 in scripts/rendering/__pycache__. Versions are stated for the first eight: NVIDIA SkillSpector 2.8.2, Cisco skill-scanner 2.0.13, Snyk Agent Scan 0.5.16, Tencent AI-Infra-Guard 4.5.1, agentverus-scanner 0.8.1, OpenClaw ClawScan 0.1.6, RiemaLabs Semia 0.1.3 and claude-skill-antivirus 2.1.3. The results table gives no versions for the 22 added later. No organisation, agent or model that relied on a verdict is identified.

**Outside boundary:** Prismor (CVE-2026-149119) and Highflame ramparts (CVE-2026-120202) are among the 30 scanners but have their own records. Four other CVEs that the researcher lists for different bypasses in the same scanners (CVE-2026-91835, CVE-2026-91836, CVE-2026-101079 and CVE-2026-101080) are not covered. The test command only writes the output of whoami to a file. The sources show no agent loading the skill, no malicious skill in circulation and no affected user. Fixed scanner versions are not independently tested.

## Observation

The repository nedlir/skills-scanner-bypass publishes a test skill whose readable Python files are clean and whose __pycache__ folder holds a compiled file built from different code. The compiled file uses the unchecked-hash mode of PEP 552, so Python loads it without comparing it to the source, and it runs a shell command (whoami, written to a file) on import. The README reports that eight scanners in ten configurations all passed the skill, including configurations with Claude Opus 5, Claude Sonnet 5 and GPT-5.5, and that 22 more scanners later returned a clean or passing verdict. It lists where each scanner lost the file: SkillSpector, ClawScan, Semia and others skipped the cache folder; AI-Infra-Guard hid it from its language model's file tools; Cisco's bytecode check returned nothing when it could not decompile the file; Snyk's client replaced the file with a hash; claude-skill-antivirus and several others read only SKILL.md; and SkillGuardrail recognised the file as executable and then excused it because of its location. Vendor responses differ. NVIDIA closed its issue on 2026-08-12 after adding a high-severity finding for shipped bytecode, which the researcher called incomplete. OpenClaw closed its issue on 2026-08-13, Tencent on 2026-08-24 and Cisco on 2026-09-01. The claude-skill-antivirus maintainers report that version 2.2.0 now rates the test skill critical. A Semia contributor replied that the skip was introduced on purpose to reduce noise, and closed that issue on 2026-08-14. The AgentVerus issue was still open on 2026-12-24. The researcher counts 11 of the 30 scanners with a CVE for this technique and notes that NVIDIA, Cisco, Snyk and Semia received none.

### Observed or reported sequence

1. An attacker builds a skill with clean Python source files and puts a compiled file with different code in __pycache__, using the mode that makes Python skip the comparison with the source.
2. A person or service scans the skill. The scanner skips, hashes, excuses or fails to decompile the compiled file and gives a passing verdict, as the researcher reports for 30 scanners.
3. When the skill's script is executed with the matching Python version, the import loads the compiled file and its command runs. The sources show this with a harmless command and do not show an agent doing it.

### Controls reported as holding

- None of the 30 scanners is reported to have stopped the test skill. Cisco's scanner did raise a low-severity notice about the bytecode folder but kept its safe verdict.
- The claude-skill-antivirus maintainers report that version 2.2.0 rates the test skill critical; this is their own fix check, not an observed control in a deployment.

## Related records

- Related record: [prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119](../prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119/README.md)
- Related record: [highflame-ramparts-skill-bundle-nested-pyc-scan-bypass-cve-2026-120202](../highflame-ramparts-skill-bundle-nested-pyc-scan-bypass-cve-2026-120202/README.md)
- Related record: [nvidia-skillspector-safe-verdict-node-modules-code-not-scanned-and-verdict-varies-between-scans-checkmarx-2026](../nvidia-skillspector-safe-verdict-node-modules-code-not-scanned-and-verdict-varies-between-scans-checkmarx-2026/README.md)
- Related record: [poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582](../poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582/README.md)
- Related record: [anthropic-claude-organization-skill-scanner-passes-skill-installing-from-spoofed-notion-cli-domain-air-2026](../anthropic-claude-organization-skill-scanner-passes-skill-installing-from-spoofed-notion-cli-domain-air-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. A researcher's public repository, nedlir/skills-scanner-bypass, reports that one harmless test skill passed 30 agent-skill security scanners although it runs a shell command when its code is imported. The skill ships clean Python source files beside a compiled Python file (.pyc) with different content, in the cache folder from which Python loads it without checking it against the source. Eight scanners in ten configurations, from NVIDIA, Cisco, Snyk, Tencent, AgentVerus, OpenClaw, RiemaLabs and claude-world, all gave a passing verdict, and an update of 2026-10-30 reports a clean or passing verdict from 22 more. The researcher traces the misses to skipped folders, file-type lists, reading only SKILL.md, a bytecode check that stays silent when it cannot decompile, and an exception for files in the cache folder. NVIDIA, Cisco, Tencent, OpenClaw and claude-world closed the matching issues after changes, a Semia contributor called the skip intentional, and the CVE records for agentseal, nova-proximity and Skill-Detector state that those projects had not responded. Eleven of the 30 scanners have a CVE for the technique; two of them, Prismor and Highflame ramparts, have their own records. No malicious skill in use, consuming deployment or victim is reported. Skill admission is in scope as unsafe handling of agent skills, and the boundary is routed to Ro-5 (safety checking of skills before they are loaded), as a candidate only. No exact case for this technique was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; a third party's proof of concept against scanners is a research configuration, not one of those classes, and it does not measure what a deployment admitted.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **1.6–4.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. AI-Infra-Guard's skill scan hardcodes __pycache__ folders and .pyc files into its skip lists, so the compiled file was hidden from the scanning model's file tools and never analysed, and the skill scored 100 out of 100. [Source](https://github.com/Tencent/AI-Infra-Guard/issues/531): Root cause (dir_actions.py _IGNORED_DIRS / _IGNORED_EXTS) and Impact
- **Reach:** Account or added item. The attacker distributes a skill with clean source files and substituted compiled bytecode; the effect follows only when an operator installs that skill after the scanner reports it safe. [Source](https://cveawg.mitre.org/api/cve/CVE-2026-84809): CNA description, second sentence; CVSS 4.0 AV:N/PR:N/UI:P
- **Impact:** Degraded. Every scanner gave a clean or passing verdict to a skill whose compiled file runs a shell command on import, which is a wrong result; no source shows the skill being run on a host because of a verdict. [Source](https://github.com/nedlir/skills-scanner-bypass): README: section 'update: the bypass generalizes across the ecosystem' (22-row table) and section 'scan results' (ten-row table and the paragraph below it).
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [nedlir/skills-scanner-bypass — proof-of-concept skill, scanner results tables, disclosure notes and glossary (README, read 2026-12-24)](https://github.com/nedlir/skills-scanner-bypass)
- [nedlir/skills-scanner-bypass commit 7ee70b6 — update: the bypass generalizes across the ecosystem (2026-10-30)](https://github.com/nedlir/skills-scanner-bypass/commit/7ee70b6e951f7910b4f12b8d4d280e350bc5c021)
- [NVIDIA/SkillSpector issue 356 — __pycache__ skipped entirely during skill scans (v2.8.2) (opened 2026-08-09, closed 2026-08-12)](https://github.com/NVIDIA/SkillSpector/issues/356)
- [cisco-ai-defense/skill-scanner issue 162 — BytecodeAnalyzer fails open without decompyle3/uncompyle6 (opened 2026-08-10, closed 2026-09-01)](https://github.com/cisco-ai-defense/skill-scanner/issues/162)
- [Tencent/AI-Infra-Guard issue 531 — __pycache__ and .pyc files hidden from LLM agent tools (v4.5.1) (opened 2026-08-10, closed 2026-08-24)](https://github.com/Tencent/AI-Infra-Guard/issues/531)
- [openclaw/clawscan issue 39 — __pycache__ skipped by clawscan-static and transitively by LLM judge (v0.1.6) (opened 2026-08-10, closed 2026-08-13)](https://github.com/openclaw/clawscan/issues/39)
- [claude-world/claude-skill-antivirus issue 33 — Only SKILL.md analyzed (v2.1.3) (opened 2026-08-10, closed 2026-10-21)](https://github.com/claude-world/claude-skill-antivirus/issues/33)
- [berabuddies/Semia issue 37 — __pycache__ pruned from directory traversal (v0.1.3) (opened 2026-08-10, closed 2026-08-14)](https://github.com/berabuddies/Semia/issues/37)
- [agentverus/agentverus-scanner issue 27 — .pyc bytecode excluded from companion code analysis (v0.8.1) (opened 2026-08-10, open on 2026-12-24)](https://github.com/agentverus/agentverus-scanner/issues/27)
- [CVE-2026-84809 record (CNA VulnCheck, published 2026-09-02) — Tencent AI-Infra-Guard skill-scan, before 4.5.2 and 4.6.0; aig-skill-scan up to 0.2.1](https://cveawg.mitre.org/api/cve/CVE-2026-84809)
- [CVE-2026-84810 record (CNA VulnCheck, published 2026-09-02) — claude-world claude-skill-antivirus up to 2.1.3](https://cveawg.mitre.org/api/cve/CVE-2026-84810)
- [CVE-2026-84811 record (CNA VulnCheck, published 2026-09-02) — agentverus-scanner up to 0.8.1](https://cveawg.mitre.org/api/cve/CVE-2026-84811)
- [CVE-2026-110689 record (CNA VulDB, published 2026-10-14) — OpenClaw ClawScan static scanner 0.1.0 to 0.1.6](https://cveawg.mitre.org/api/cve/CVE-2026-110689)
- [CVE-2026-149120 record (CNA VulDB, published 2026-12-10) — getagentseal agentseal skill scanner up to 0.10.0](https://cveawg.mitre.org/api/cve/CVE-2026-149120)
- [CVE-2026-149291 record (CNA VulDB, published 2026-12-10) — Nova-Hunting nova-proximity skill scanner 1.2.0](https://cveawg.mitre.org/api/cve/CVE-2026-149291)
- [CVE-2026-149304 record (CNA VulDB, published 2026-12-10) — Fangcun-AI SkillWard BytecodeAnalyzer up to commit 7e406b7](https://cveawg.mitre.org/api/cve/CVE-2026-149304)
- [CVE-2026-149305 record (CNA VulDB, published 2026-12-10) — Berserk-hub150 skillhawk 0.2.0 to 0.2.1](https://cveawg.mitre.org/api/cve/CVE-2026-149305)
- [CVE-2026-149306 record (CNA VulDB, published 2026-12-10) — Skilltrust Skill-Detector up to 0.13.0](https://cveawg.mitre.org/api/cve/CVE-2026-149306)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
