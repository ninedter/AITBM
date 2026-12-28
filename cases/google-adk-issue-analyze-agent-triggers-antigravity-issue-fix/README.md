# ADK issue-analyze agent triggers the Antigravity issue-fix workflow and exposes CI secrets

**Date:** 2026-08-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: google/adk-python issue-analyze.yml, run automatically on newly opened issues, including those from external users, with the adk-bot PAT and GCP credentials in its environment, able to post /adk-issue-fix as the collaborator adk-bot; issue-fix.yml, whose Antigravity-SDK agent (scripts/run_antigravity.py) had a run_command deny policy permitting only metacharacter-free gh or git commands, ungated file-write tools, GITHUB_TOKEN set to the adk-bot PAT, and ADK_GCP_SA_KEY and GOOGLE_API_KEY in the runner environment.

**Outside boundary:** The PAT's scopes and whether it could push to main are not publicly known; Google described reduced impact because of an additional internal import and review step before code reaches the codebase. Where the video proof of concept ran is not stated. The PR-triage handoff is a separate child record. No malicious commit or victim compromise is established.

## Observation

Pillar reported that an attacker who opens an issue could prompt the issue-analyze agent to post the /adk-issue-fix trigger as the collaborator adk-bot, starting the Antigravity fix workflow. Its allowlist of gh and git commands could be evaded through git hooks or aliases and ungated file writes, and the permitted tools already carried the adk-bot PAT. A video proof of concept showed prompt injection leading to exfiltration of the PAT. Google removed the three workflows in commit 66730e9 and confirmed the fix on July 21, 2026.

### Observed or reported sequence

1. An external issue carried instructions that made issue-analyze post /adk-issue-fix as adk-bot.
2. The collaborator comment satisfied the issue-fix trust gate and started the Antigravity agent.
3. git-based allowlist evasion and ungated file writes allowed runner commands that exposed the adk-bot PAT.

## Related records

- Parent record: [google-adk-python-agent-to-agent-ci-privilege-crossings](../google-adk-python-agent-to-agent-ci-privilege-crossings/README.md)
- Related record: [google-adk-python-agent-to-agent-ci-privilege-crossings](../google-adk-python-agent-to-agent-ci-privilege-crossings/README.md)

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. No exact case for this boundary was found in the checked 149-flow AIDEFEND SecureFlow catalog (accessed 2026-10-28), which includes its 73 MITRE ATLAS case-study conversions; this is a dated negative, not universal absence. SecureFlow SF-0051 covers only the PR-triage handoff, and the sources supply no assessment of record or confirmed incident for this second boundary. Cn-1 and Cn-2 admit only those classes, so the class gate is not met; the adk-bot PAT's scopes are also not publicly known.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. A trust gate accepted the trigger because the first agent posted it as a collaborator, and the command allowlist was evaded through git hooks or aliases and file writes. [Source](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository): A new Agent is Calling you; Looking for the RCE
- **Reach:** Anyone. Pillar reports that an attacker only had to open an issue whose text prompted the issue-analyze agent. [Source](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository): A new Agent is Calling you
- **Impact:** Full control. Evading the allowlist allowed commands on the workflow runner, and a video proof of concept showed the bot's access token being sent out. [Source](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository): Looking for the RCE
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Pillar Security, I'll Just Call You: Agent-to-Agent Privilege Boundary Failures in CI/CD on Google's ADK Repository (2026-08-03)](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository)
- [Researcher mirror of the same report with the full disclosure timeline — danusminimus (2026-08-03)](https://danusminimus.github.io/posts/Ill-Just-Call-You-Agent-To-Agent-Privilege-Boundary-Failures-In-CI-CD-On-Googles-ADK-Repository/)
- [google/adk-python commit 66730e9 — fix: remove the issue/PR triage and fix agent workflows](https://github.com/google/adk-python/commit/66730e9d87915a9371b10ecf3ae9a0c37c4aba04)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
