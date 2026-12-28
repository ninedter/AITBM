# Miasma Targets Repository-Local Trust in Claude Code, Gemini CLI, Cursor, and VS Code

**Date:** 2026-08-24

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** StepSecurity observed the malicious Azure/durabletask commit and repository shutdown; it describes hooks that would run if a developer opens the repository in affected assistants.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

StepSecurity reports a malicious commit in Azure/durabletask and says it verified 73 related repository disablements through GitHub API responses. The added settings and task files could launch the shared payload when relevant sessions or folder-open behavior occurred; observed developer execution is not shown.

## Scoring disposition

StepSecurity reports no observed execution on a bounded developer-agent host; a planted hook and repository action alone do not prove an AI boundary failed.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Several products. The malicious commit carried files aimed at four coding tools, and no single product's control is described as failing or shown executing.

## Sources

- [AIDEFEND in Action — Miasma Targets Repository-Local Trust in Claude Code, Gemini CLI, Cursor, and VS Code](https://aidefendlabs.com/en/aia/2026-08/016-miasma-ai-coding-agent-settings-worm.html)
- [Primary source — Miasma Worm Hits Microsoft Again: Azure Functions Action and 72 Other Repositories Disabled (StepSecurity, 2026-06-05)](https://www.stepsecurity.io/blog/miasma-worm-hits-microsoft-again-azure-functions-action-and-72-other-repositories-disabled-after-supply-chain-attack-targeting-ai-coding-agents)
- [AIDEFEND SecureFlow — Miasma Repository Settings Trigger Credential Harvester](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0031-miasma-ai-coding-agent-settings-worm)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
