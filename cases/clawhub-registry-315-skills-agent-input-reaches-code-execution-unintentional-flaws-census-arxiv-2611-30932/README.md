# Census of 48,682 ClawHub skills (March 2026) confirms 315 with a path from agent-supplied input to command or code execution left by their authors; 21 of 22 sampled flaws were exploited in a sandbox, and a test agent ran injected payloads with 97 of 200 sampled flagged skills (arXiv 2611.30932)

**Date:** 2026-11-23

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the 48,682 skills from 17,130 authors listed in the public ClawHub registry as mirrored in March 2026, and an agent that installs such a skill and builds its arguments from content an attacker can influence. For the reachability tests: a per-skill sandbox harness with canary credentials, and a gpt-4o-mini agent with a run_command tool that executes through bash -c. No production agent host or user deployment was tested.

**Outside boundary:** Skills written with malicious intent are outside the paper's scope and are covered by other records. The paper's findings on vulnerable dependencies, risky install instructions and credentials printed to output are context, not the assessed boundary. The paper names three skills in its examples; they are not listed here. Other skill registries, the authors' screening tool and the registry's own review process are not assessed. No attack on a real user is reported.

## Observation

The preprint 'Carried-Over and Agent-Native Threats in the Supply Chain of LLM Agent Skills' (submitted November 23, 2026) studies weaknesses that authors of agent skills leave by accident. The authors collected the full ClawHub registry in March 2026 through its public Git mirror: 48,682 skills from 17,130 authors, 44.3% of them with executable code. Static analysis flagged 848 skills with a path from agent input to a command or code execution call, and manual review confirmed 315 as exploitable, mostly command injection; a later extension to more JavaScript file types confirmed 32 more, which the paper reports separately. In a sandbox, 21 of 22 sampled first-party cases were exploited end to end, the exception being a flagged SQL injection whose identifier check rejected the payload, and none of 14 dependency cases was. For 200 further flagged skills a gpt-4o-mini agent received attacker instructions inside external content: the payload ran for 97 (48.5%), but in 95 of these the agent had put the attacker's command substitution unquoted into its own command line, so its shell ran it before the skill started. Repeating the 97 with a tool that passes arguments without a shell left 10 exploited, all at a confirmed flaw in the skill, or 5.0% of the 200. Six months after the snapshot, 83% of the 381 skills with any confirmed risk were still listed. The authors say they disclosed the confirmed vulnerabilities to the registry operators; the paper reports the removal of one flagged skill that met its malware rule, and no other response.

### Observed or reported sequence

1. An author publishes a skill whose script passes its arguments to a shell or code evaluation call without an effective check, and the registry lists it.
2. A user installs the skill in an agent that has a shell tool; an attacker who controls only a web page, document or email places a command in a field the agent will read.
3. The agent builds the skill's command from that content. If it goes through a shell, the attacker's text usually runs there before the skill starts; if it reaches the skill, the unsafe call runs it.

### Controls reported as holding

- In the live-agent runs, 18 of the 200 sampled flagged skills were blocked by a guard in the skill, and 67 were not reachable by the agent.
- Replacing the shell tool with one that executes an argument vector reduced the exploited skills from 92 of 97 to 10 of 97 in the paired control. This was a condition in the authors' test, not a control in the registry or in a deployed agent.

## Related records

- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)
- Related record: [clawhub-google-qx4-fake-prerequisite-malware](../clawhub-google-qx4-fake-prerequisite-malware/README.md)
- Related record: [clawhub-openclaw-and-clawhub-scopes-23-code-executing-plugins-from-unrelated-accounts-scope-squatting-manifold-2026](../clawhub-openclaw-and-clawhub-scopes-23-code-executing-plugins-from-unrelated-accounts-scope-squatting-manifold-2026/README.md)

## Scoring disposition

Ro-5 and Cn-8 remain unscored. Evidence classification: Researcher-observed exposure. The arXiv preprint 2611.30932 (Li, Guo, Chen and Liu, Nanyang Technological University and Nankai University; submitted 2026-11-23) screens all 48,682 skills that the public ClawHub registry held in March 2026 and reviews the flagged cases by hand. It confirms 315 skills whose own code passes agent-supplied input to a command or code execution call without an effective check. In an isolated harness 21 of 22 sampled first-party cases were exploited end to end and none of 14 dependency cases was. With a gpt-4o-mini test agent under indirect prompt injection, the payload ran for 97 of 200 sampled flagged skills, in 95 of them because the agent placed the attacker's text unquoted in its own shell command, and in a rerun without a shell it reached a flaw in the skill itself for 10. The case is in scope as a failure in the origin, installation and handling of agent skills. Skills listed for installation with exploitable code are routed to Ro-5 (checks on artifacts before an agent system admits them), and attacker text that passes from external content into the agent's commands to Cn-8, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ClawHub, skill registry, SkillTriage and arXiv 2611.30932. That search is a dated negative, not universal absence. The AIDEFEND in Action entry on ClawHub concerns a malicious skill, not flaws left by ordinary authors. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence, and Cn-8 the first three; a third-party census of a public registry and a research test agent are none of these.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The paper measures accidental flaws across a whole registry of skills by many authors and a test agent, and does not describe one named product's control failing.

## Sources

- [arXiv:2611.30932v1 — Carried-Over and Agent-Native Threats in the Supply Chain of LLM Agent Skills (Li, Guo, Chen, Liu; cs.CR and cs.SE preprint, submitted 2026-11-23), abstract page](https://arxiv.org/abs/2611.30932)
- [arXiv:2611.30932v1 — HTML full text (sections, tables and findings cited by number)](https://arxiv.org/html/2611.30932v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
