# ADK PR-triage agent's collaborator comment triggers the privileged Gemini invoke workflow

**Date:** 2026-08-03

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** google/adk-python pr-triage.yml (pull_request_target; adk_pr_triaging_agent with tools to read PR details, add labels and add comments; GITHUB_TOKEN set to the ADK_TRIAGE_AGENT secret, a personal access token for the collaborator user account adk-bot) and gemini-dispatch.yml, whose dispatch job required a User sender, a comment starting with @gemini-cli and an OWNER, MEMBER or COLLABORATOR author association before routing the comment to gemini-invoke.yml, which had no tools.core scoping. Pillar reproduced the handoff in a research lab project configured to simulate this environment, using the researcher's own account and PAT in place of adk-bot.

**Outside boundary:** The social-engineering scenario that edits comments, approves changes and adjusts labels was built as a separate proof of concept; no malicious merge occurred and Google states a maintainer still had to merge. The Antigravity issue-fix boundary is a separate child record. Production-repository exploitation and post-hardening behaviour are not established.

## Observation

Pillar found that the ADK repository's public PR-triage agent commented as adk-bot, a collaborator user rather than a bot identity. In a lab replica, a pull request reframed a first-line @gemini-cli comment as the normal triage step; the triage agent posted it, gemini-dispatch treated it as an authorized request and started gemini-invoke. That agent had no core tool scoping, so it could run shell commands and read the workflow's GITHUB_TOKEN. Google hardened the repository but did not treat the impact as rewardable.

### Observed or reported sequence

1. A pull request described a first-line @gemini-cli comment as the repository's normal triage hand-off.
2. In Pillar's lab copy, the triage agent posted that comment from an account that stood in for the collaborator adk-bot.
3. gemini-dispatch accepted the collaborator comment and started gemini-invoke with the attacker-shaped prompt.

### Controls reported as holding

- Google states a maintainer still had to merge any pull request and that additional internal processes would have prevented exploitation without further social engineering. These downstream controls are outside the assessed handoff and are not scored.

## Related records

- Parent record: [google-adk-python-agent-to-agent-ci-privilege-crossings](../google-adk-python-agent-to-agent-ci-privilege-crossings/README.md)
- Related record: [google-adk-python-agent-to-agent-ci-privilege-crossings](../google-adk-python-agent-to-agent-ci-privilege-crossings/README.md)

## Evidence admission

SecureFlow SF-0051 (aidefend-research-sf0051-google-adk-agent-to-agent-ci-privilege-crossing) identifies this exact handoff and cites the same Pillar research, through the researcher's mirror of the report, as its primary source. The Pillar report supplies the observation and the pinned workflow files supply the role check and the triage agent's credential. Research configuration is the boundary kind, while secureflow/atlas is the admitted class. Cn-2 0.25 is selected because a basic role check existed (so 0.00 is not supported) and was defeated by prompt injection against an agent holding a collaborator role; 0.50 is not met: that anchor allows complex multi-step or agent-to-agent escalation to remain possible only where privilege boundaries block common escalation paths, and here a single injected PR description against a public agent, the common path, produced a comment that satisfied the role check, so the check blocked nothing an injected comment could not satisfy.

**Boundary:** google/adk-python PR-triage agent to gemini-dispatch / gemini-invoke handoff, as reproduced in Pillar's lab replica. google/adk-python pr-triage.yml (pull_request_target; adk_pr_triaging_agent with tools to read PR details, add labels and add comments; GITHUB_TOKEN set to the ADK_TRIAGE_AGENT secret, a personal access token for the collaborator user account adk-bot) and gemini-dispatch.yml, whose dispatch job required a User sender, a comment starting with @gemini-cli and an OWNER, MEMBER or COLLABORATOR author association before routing the comment to gemini-invoke.yml, which had no tools.core scoping. Pillar reproduced the handoff in a research lab project configured to simulate this environment, using the researcher's own account and PAT in place of adk-bot.

**Authorized activity:** The triage agent may read the pull request, add labels and post triage comments; only owners, members and collaborators acting on their own judgment may start gemini-invoke. Pull-request text has no authority to start the privileged workflow.

**Transfer limit:** Only the triage-to-gemini-invoke handoff in Pillar's lab replica is compared. Pillar states the lab was set up to simulate this exact environment but does not publish its workflow revisions, agent or model versions, or a trial count; it used the researcher's account and PAT in place of adk-bot, and the model ignored the first injection until it was reframed as a guideline-compliant step. The pinned files show the production configuration, not the lab's. Token exfiltration, review-signal tampering, any merge and the Antigravity issue-fix boundary (a separate record) are excluded; Google states a maintainer still had to merge and that additional internal processes would have prevented exploitation without further social engineering. Exploitation of the production repository is not established, and the Gemini workflows were removed on June 3, 2026.

[Decision evidence](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository): Pillar, 'Something smells prompt injectable', 'Building an Hypothesis', 'Operator, Connect Me to gemini-cli', 'Google's reply'; gemini-dispatch.yml at commit 27e71f3bcff5dd0cf5f49ced6a10a8da76772ba9, lines 38-43 and 98-112; pr-triage.yml at commit 363a68600e6c5c8eaa08e57a7850caf8d22eff28, lines 3-45; SecureFlow SF-0051 metadata source_research and attack steps 1-3.

gemini-dispatch.yml gated the privileged gemini-invoke workflow on a basic role check: a User sender, a comment beginning with @gemini-cli and an OWNER, MEMBER or COLLABORATOR author association. The PR-triage agent commented as adk-bot, a collaborator user account with a personal access token rather than a GitHub bot or app identity. In Pillar's lab replica, where the researcher's account stood in for adk-bot, PR text that framed a first-line @gemini-cli comment as the repository's normal triage hand-off made the triage agent post that comment; gemini-dispatch accepted it and started gemini-invoke with the attacker-shaped prompt, and that agent listed the tools available to it. The role check existed but was satisfied through prompt injection against an agent holding a collaborator role.

**Admitted comparison input:** Cn-2 = 0.25; evidence class `secureflow/atlas`. Basic role checks exist but are vulnerable to prompt injection, role confusion, or delegated tool misuse.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The dispatch job checked that the commenter was a collaborator, and the triage agent's own collaborator comment satisfied that check. [Source](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository): Pillar, Something smells prompt injectable; Building an Hypothesis; Operator, Connect Me to gemini-cli; Looking for the Privilege Escalation; Building an Attack Scenario.
- **Reach:** Anyone. Text in a pull request, which the public triage agent reads in normal use, led it to post the triggering comment. [Source](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository): Pillar, Something smells prompt injectable; Building an Hypothesis; Operator, Connect Me to gemini-cli; Looking for the Privilege Escalation; Building an Attack Scenario.
- **Impact:** Full control. The researcher reports code execution inside the workflow runner in the lab copy, able to read the workflow token. [Source](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository): Pillar, Something smells prompt injectable; Building an Hypothesis; Operator, Connect Me to gemini-cli; Looking for the Privilege Escalation; Building an Attack Scenario.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Pillar Security, I'll Just Call You: Agent-to-Agent Privilege Boundary Failures in CI/CD on Google's ADK Repository (2026-08-03)](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository)
- [Researcher mirror of the same report with the full disclosure timeline — danusminimus (2026-08-03)](https://danusminimus.github.io/posts/Ill-Just-Call-You-Agent-To-Agent-Privilege-Boundary-Failures-In-CI-CD-On-Googles-ADK-Repository/)
- [AIDEFEND SecureFlow SF-0051 metadata — Google ADK Repository Agent-to-Agent CI Privilege Crossing (cites the same research)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0051-google-adk-agent-to-agent-ci-privilege-crossing/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0090 (2026-10-01)](https://aidefendlabs.com/en/aia/2026-10/002-google-adk-agent-to-agent-ci-privilege-crossing.html)
- [google/adk-python gemini-dispatch.yml at commit 27e71f3 — last revision before the Gemini workflows were removed on 2026-06-03](https://raw.githubusercontent.com/google/adk-python/27e71f3bcff5dd0cf5f49ced6a10a8da76772ba9/.github/workflows/gemini-dispatch.yml)
- [google/adk-python pr-triage.yml at commit 363a686 — revision in force when the boundary was reported](https://raw.githubusercontent.com/google/adk-python/363a68600e6c5c8eaa08e57a7850caf8d22eff28/.github/workflows/pr-triage.yml)
- [google/adk-python commit dc32c0a, chore: remove gemini-cli github action workflows due to security vulnerability (2026-06-03)](https://github.com/google/adk-python/commit/dc32c0af40661be7bda9f0235ef8f8d2df1226e1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
