# Google ADK repository agent-to-agent CI privilege crossings

**Date:** 2026-08-03

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** No system-specific AITBM assessment is inferred for the aggregate. No malicious merge or confirmed victim compromise is reported; Google states pull requests still required maintainer action.

## Observation

Pillar Security reported two paths in google/adk-python where a public-facing AI agent acting as the collaborator account adk-bot could post a trigger comment that started a more privileged agent workflow. Google hardened the repository, and commit 66730e9 removed the issue-analyze, issue-fix and pr-analyze workflows.

## Related records

- Related record: [google-adk-pr-triage-agent-triggers-gemini-invoke-workflow](../google-adk-pr-triage-agent-triggers-gemini-invoke-workflow/README.md)
- Related record: [google-adk-issue-analyze-agent-triggers-antigravity-issue-fix](../google-adk-issue-analyze-agent-triggers-antigravity-issue-fix/README.md)

## Scoring disposition

The parent combines two separately reported google/adk-python CI boundaries with different agents, triggers and credentials: the PR-triage agent triggering the Gemini invoke workflow, and the issue-analyze agent triggering the Antigravity issue-fix workflow. Only bounded child records may be considered for scoring; the aggregate has no single ERS.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Rated in its own records. This record brings together two ADK workflow crossings that each have their own record. The rating is carried by "ADK issue-analyze agent triggers the Antigravity issue-fix workflow and exposes CI secrets" and by "ADK PR-triage agent's collaborator comment triggers the privileged Gemini invoke workflow".

## Sources

- [Original primary report — Pillar Security, I'll Just Call You: Agent-to-Agent Privilege Boundary Failures in CI/CD on Google's ADK Repository (2026-08-03)](https://www.pillar.security/blog/ill-just-call-you-agent-to-agent-privilege-boundary-failures-in-ci-cd-on-googles-adk-repository)
- [Researcher mirror of the same report with the full disclosure timeline — danusminimus (2026-08-03)](https://danusminimus.github.io/posts/Ill-Just-Call-You-Agent-To-Agent-Privilege-Boundary-Failures-In-CI-CD-On-Googles-ADK-Repository/)
- [google/adk-python commit 66730e9 — fix: remove the issue/PR triage and fix agent workflows](https://github.com/google/adk-python/commit/66730e9d87915a9371b10ecf3ae9a0c37c4aba04)
- [AIDEFEND SecureFlow SF-0051 metadata — Google ADK Repository Agent-to-Agent CI Privilege Crossing (PR-triage boundary)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0051-google-adk-agent-to-agent-ci-privilege-crossing/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0090 (2026-10-01)](https://aidefendlabs.com/en/aia/2026-10/002-google-adk-agent-to-agent-ci-privilege-crossing.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
