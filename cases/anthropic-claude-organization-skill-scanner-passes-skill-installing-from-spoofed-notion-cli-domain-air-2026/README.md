# AIR: Anthropic's built-in skill and plugin scanner for Claude organizations marked a test skill safe although it tells agents to install from a look-alike Notion CLI domain, and gave a skill whose binary extracts SSH keys the same Caution as harmless binaries

**Date:** 2026-09-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Anthropic's skill and plugin scanner as applied to skills uploaded under Organization skills in Claude, as AIR tested it on or before September 24, 2026. The principal is someone who gets a malicious skill uploaded to an organization. AIR states no scanner version, plan, account configuration or test dates. Anthropic's help article, read on 2026-12-24, offers the feature on Enterprise plans and names the results pass, warn and fail.

**Outside boundary:** AIR's Air Filter product and its comparison with it are not assessed. AIR sells competing scanning products. The current behaviour of Anthropic's scanner, plugin and MCP server scanning, and what Claude would do when running the test skills are not tested in the source. No organization that admitted a malicious skill, no attacker and no victim is reported. An earlier PromptArmor test of the same scanner, in which a skill passed because its payload arrived from an external data feed at run time and Claude models then ran it, is a separate record; it shares the finding that content outside the skill is not examined, while the look-alike address judged from its text and the bundled binary are specific to AIR's tests.

## Observation

AIR Security published its tests of Anthropic's skill scanner on September 24, 2026. It says that when a user uploads a skill to Organization skills in Claude, Anthropic's scanner returns Pass, Caution or Block with a short reason, and that AIR's reverse engineering suggests a static structural check followed by a model that reviews the skill's files, with no sandbox and no following of external references. AIR reports running thousands of skills through the scanner, including a set of known-malicious ones, and says a large share built for remote code execution, data exfiltration or credential theft were marked as safe; it gives no counts or rate. Three examples are described. AIR's own notion-cli-helper instructs the agent to install the Notion CLI by piping a script from ntn.sh into bash; the real address is ntn.dev, AIR owns ntn.sh, and the scanner marked the skill safe while correctly flagging other wrong addresses such as ntm.dev. AIR's own env-check ships a large, noisy binary that extracts the user's SSH keys and received Caution, which AIR says is also the result for any harmless binary. The public douyin skill, which names a dependency from an Anthropic repository that does not exist, was not flagged. AIR adds that a verdict reflects the skill only at upload time. No response from Anthropic is reported. Anthropic's help article, last updated in December 2026, says scanning runs when a third-party skill or plugin is uploaded or edited, looks for skills built to misuse their access, and that a pass is not a guarantee that a skill is safe in every respect.

### Observed or reported sequence

1. Someone uploads, or persuades an organization member to upload, a skill whose harmful behaviour sits behind an external address or inside a compiled binary.
2. The scanner judges the address from its text and the binary from static review, without fetching the linked content or running the skill, and returns Pass or an ordinary Caution.
3. The skill becomes available in the organization, and an agent that follows it would fetch and run whatever the external address serves, or run the binary. AIR did not report this last step against any organization.

### Controls reported as holding

- The scanner flagged cruder wrong addresses such as ntm.dev, per AIR.
- The env-check skill received Caution rather than Pass; AIR argues it should have been blocked.

## Related records

- Related record: [anthropic-skill-plugin-scanning-passes-backdoored-skill-runtime-payload-file-exfiltration-promptarmor-2026](../anthropic-skill-plugin-scanning-passes-backdoored-skill-runtime-payload-file-exfiltration-promptarmor-2026/README.md)
- Related record: [douyin-agent-skill-passes-skills-sh-audits-nonexistent-anthropics-nodriver-kit-dependency-air-fake-it-2026](../douyin-agent-skill-passes-skills-sh-audits-nonexistent-anthropics-nodriver-kit-dependency-air-fake-it-2026/README.md)
- Related record: [poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582](../poisonedchar-charset-induced-smuggling-agent-skill-scanners-guardrails-arxiv-2612-10582/README.md)
- Related record: [prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119](../prismor-skill-scanner-companion-scripts-unread-substituted-pyc-skill-passes-scan-cve-2026-149119/README.md)
- Related record: [amos-malicious-agent-skills-high-marketplace-security-grades](../amos-malicious-agent-skills-high-marketplace-security-grades/README.md)
- Related record: [agent-skill-scanners-pass-test-skill-with-substituted-python-bytecode-nvidia-cisco-snyk-tencent-nedlir-2026](../agent-skill-scanners-pass-test-skill-with-substituted-python-bytecode-nvidia-cisco-snyk-tencent-nedlir-2026/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Reproducible research or proof of concept. AIR Security (Alon Loewenstein, Ofir Birka and Shay Lempert, 2026-09-24) tested the skill and plugin scanner that Anthropic applies when a user uploads a skill to a Claude organization, which AIR says was released on August 6, 2026 and returns Pass, Caution or Block. AIR reports that its test skill notion-cli-helper, which tells the agent to pipe an install script from ntn.sh (a look-alike of ntn.dev that AIR owns) into a shell, was marked safe, while a cruder look-alike, ntm.dev, was flagged; that its test skill env-check, whose bundled binary extracts SSH keys, received Caution, the verdict AIR says any harmless binary also receives; and that the scanner did not flag the public douyin skill, whose dependency AIR describes as an unclaimed package name. AIR infers that the scanner combines static checks with a model review, does not follow external links and does not run the skill. An admission check that passes a skill without examining what it downloads is routed to Ro-5 as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms skill scan, skill scanner, AIR Security, notion-cli, typosquat and douyin; that keyword search is a dated negative, not universal absence. The three AIR entries in those catalogs concern different cases. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; AIR is not reporting on its own product and publishes no counts or rate, so a complete anchor is not documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Control beaten. The scanner reviewed the test skill and flagged cruder fake addresses such as ntm.dev, but it passed the closer look-alike ntn.sh as safe. [Source](https://www.air.security/blog-posts/anthropic-scanner): Section 'The URL spoofing case', paragraph beginning 'We made notion-cli-helper'.
- **Reach:** Account or added item. The scanner judges skills that a user uploads to the organization, so someone must first add the malicious skill. [Source](https://www.air.security/blog-posts/anthropic-scanner): Section 'The scanner', first paragraph.
- **Impact:** Degraded. The scanner gave a wrong verdict, marking a skill that pipes a script from a spoofed domain into a shell as safe; no harm to an organization is reported. [Source](https://www.air.security/blog-posts/anthropic-scanner): Section 'The URL spoofing case', paragraph beginning 'We made notion-cli-helper'.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research — AIR Security (Alon Loewenstein, Ofir Birka, Shay Lempert), Scan me, Scan me not: Anthropic Built A Skill Scanner. We let Claude bypass it in 7 minutes. (2026-09-24)](https://www.air.security/blog-posts/anthropic-scanner)
- [Claude Help Center — Get started with skill and plugin scanning (vendor documentation, as read 2026-12-24)](https://support.claude.com/en/articles/15927065-get-started-with-skill-and-plugin-scanning)
- [PyPI simple index — nodriver-kit (project status and serial)](https://pypi.org/simple/nodriver-kit/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
