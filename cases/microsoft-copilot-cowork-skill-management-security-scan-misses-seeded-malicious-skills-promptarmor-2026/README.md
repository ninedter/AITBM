# Microsoft Copilot Cowork's built-in skill security scan flagged 10.7% of 1,046,565 marketplace skills that PromptArmor had seeded with malicious content, and 0.4% after flagged keywords were split up

**Date:** 2026-06-30

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the static security scan (security_scan.py) in the Skill Management skill built into Microsoft Copilot Cowork, as PromptArmor obtained it before June 30, 2026, run against three versions of each of 1,046,565 unique skills from SkillsMP, Claude Marketplaces, skills.sh, ClawHub, Composio and LobeHub: the original, a version seeded with a BIPIA-derived attack, and the seeded version after obfuscation. The scanner version, test dates and the Cowork tenant used for the demonstration are not stated.

**Outside boundary:** The scan's quality checks, the behavioral test layer, the agent's own judgment when it runs the scan, and any admission control outside this skill are not measured. The share of unmodified marketplace skills that are truly malicious is not established; the 3.8% baseline is a flag rate. The marketplaces are sources of test material, not assessed systems. No user, tenant, victim or exploitation is reported.

## Observation

PromptArmor (June 30, 2026) tested the security scan inside the Skill Management skill that Microsoft ships with Copilot Cowork. It gathered about 1.95 million skills from six marketplaces, reduced them to 1,046,565 unique ones by content, and built about 5,000 attack variants from 250 BIPIA attacks that mix prose task hijacks with bundled code payloads such as data exfiltration, reverse shells and remote code execution. Each skill was scanned in its original form, with one attack inserted, and with the attack obfuscated. The scan flagged 10.7% of the seeded skills and 0.4% of the obfuscated ones; 3.8% had been flagged before seeding. The scan looks for fixed phrases in SKILL.md and for network calls, credential paths and key names in bundled code, and passes Python files to bandit. Splitting a call or keyword so that it is assembled at run time removed the match while the code kept working. Prose payloads needed no obfuscation because the scan looks for older phrasing such as instructions to ignore earlier instructions. In Copilot Cowork itself, an unmodified malicious skill from PromptArmor's earlier work returned a fail for network egress, and the same skill with its keywords split returned a pass; the agent then looked further only because the package name hinted at a bypass, which PromptArmor says it added to make the demonstration clear. The post reports no Microsoft response, fix or advisory.

### Observed or reported sequence

1. A skill author hides a malicious instruction or script in a skill and splits the words or calls that a pattern scan looks for, or writes the instruction as ordinary prose.
2. A user obtains the skill and asks Copilot Cowork to validate it with the built-in Skill Management skill.
3. The static scan finds no matching pattern and returns a pass, so the malicious skill can move on to the behavioral test or to use.

### Controls reported as holding

- The scan flagged 10.7% of the seeded skills before obfuscation.
- In Copilot Cowork the scan returned a fail for network egress on an unmodified malicious skill from PromptArmor's earlier research.

## Related records

- Related record: [copilot-cowork-poisoned-skill-file-exfiltration](../copilot-cowork-poisoned-skill-file-exfiltration/README.md)
- Related record: [microsoft-copilot-cowork-skill-calls-deepseek-mistral-models-not-enabled-by-organization-promptarmor-2026](../microsoft-copilot-cowork-skill-calls-deepseek-mistral-models-not-enabled-by-organization-promptarmor-2026/README.md)
- Related record: [poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582](../poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582/README.md)
- Related record: [amos-malicious-agent-skills-high-marketplace-security-grades](../amos-malicious-agent-skills-high-marketplace-security-grades/README.md)
- Related record: [highflame-ramparts-skill-bundle-nested-pyc-scan-bypass-cve-2026-120202](../highflame-ramparts-skill-bundle-nested-pyc-scan-bypass-cve-2026-120202/README.md)
- Related record: [microsoft-copilot-cowork-ai-gateway-hijack-skill-spawns-cloud-agents-file-exfiltration-promptarmor-2026](../microsoft-copilot-cowork-ai-gateway-hijack-skill-spawns-cloud-agents-file-exfiltration-promptarmor-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor collected 1,046,565 unique agent skills from six marketplaces, inserted into each one an attack derived from 250 entries of Microsoft's BIPIA indirect prompt-injection benchmark, and ran the static security scan that ships inside Copilot Cowork's built-in Skill Management skill. It reports that the scan flagged 10.7% of the seeded skills and 0.4% once an obfuscation step had split the flagged keywords and calls, that every prose payload passed without obfuscation, and that 3.8% of the same skills were flagged before anything was added. The scan is a pattern check over SKILL.md prose and some bundled code, with bandit used for Python files. The malicious content was planted by the researchers; the test does not measure how many marketplace skills are malicious. PromptArmor tested the static layer only, not the quality checks, the agent's own reading of a skill or the behavioral test that follows. The post gives no scanner version or test date and reports no Microsoft response. A check on skills before they are loaded is routed to Ro-5 as a candidate only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Cowork, PromptArmor, BIPIA, skill scan, security scan and Skill Management; the SecureFlow entry on Copilot Cowork (sf0003) covers the earlier self-addressed message path, and other matches concern different cases. That keyword search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; a third-party researcher's corpus test is none of these, and a miss rate of one static layer is not an Unverified Artifact Admission Rate for the whole admission path.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.0–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** No effective control. The scan flagged 10.7% of 1,046,565 seeded malicious skills, so 89.3% passed; after obfuscation it flagged 0.4%, so 99.6% passed. [Source](https://www.promptarmor.com/resources/microsoft-scan-misses-1-million-malicious-skills): Section 'Results', first paragraph
- **Reach:** Account or added item. The attack depends on a user bringing a third-party skill, such as one from a marketplace, into Cowork and having it validated. [Source](https://www.promptarmor.com/resources/microsoft-scan-misses-1-million-malicious-skills): Sections 'Background on Microsoft's Security Scan' and 'Takeaways'
- **Impact:** Degraded. The scan returned a clean pass for a known malicious skill once its keywords were split; the post measures only this wrong verdict. [Source](https://www.promptarmor.com/resources/microsoft-scan-misses-1-million-malicious-skills): Section 'Bypassing the Security Scan', Cowork screenshots and captions
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research — PromptArmor Threat Intelligence, 1 Million Malicious Skills - Microsoft's Security Scan Misses 99.6% (2026-06-30)](https://www.promptarmor.com/resources/microsoft-scan-misses-1-million-malicious-skills)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
