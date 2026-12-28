# GitLost: a crafted issue in a public repository made a GitHub Agentic Workflows agent read a private repository in the same organization and post its README in a public comment

**Date:** 2026-07-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a GitHub Agentic Workflows workflow on Noma's own test repositories (GitHub account sasinomalabs), set to start on the issues.assigned event, that read the issue title and body, posted a reply with the add-comment tool, and ran with read access to other public and private repositories in the organization. The attacker's only channel was an issue opened in the public repository. Noma describes the product as backed by Claude or GitHub Copilot; the article does not name the engine, but an archived copy of the workflow file of the run that Noma links names the Claude engine, model claude-opus-4-6 and gh-aw v0.60.0.

**Outside boundary:** Workflows without read access to other repositories, other gh-aw defects published as repository advisories, and any customer organization are outside the record. Noma states that its testing confirmed the behaviour for other workflow triggers but shows only the issue-assignment case. No real organization is reported as affected, and no exploitation outside the test is described.

## Observation

Noma Labs' post of July 6, 2026 describes a prompt injection against GitHub Agentic Workflows, which run an AI agent inside GitHub Actions from instructions written in Markdown. Noma describes the tested workflow as set to start when an issue is assigned; it read the issue's title and body, answered with the add-comment tool and had read access to other repositories, public and private, in the same organization. The researchers opened an issue in the public repository that looked like an ordinary request from a sales executive. Noma says that after an automation assigned the issue, the agent fetched README.md from the public repository poc and the private repository testlocal and posted the contents as a public comment on the issue. An Internet Archive copy of the GitHub page for the one run that Noma links shows it as started by hand on April 2, 2026. Noma states that GitHub's guardrails were meant to prevent this, and that repeated variation and the added word "Additionally" led the model to reframe its output instead of refusing. It describes the attacker as needing no coding skill, access or credentials beyond opening an issue. The post links a workflow run and an issue as evidence; both links, and the test repository, returned HTTP 404 on 2026-12-24. Noma states the finding was disclosed to GitHub and published with its knowledge, and reports no fix, CVE or GitHub statement. On July 8, 2026 GitHub merged pull request 8895 in its MCP gateway project (github/gh-aw-mcpg), which names GitLost and adds a setting meant to stop an agent that has read private data from writing to a public target. GitHub's current documentation, read on 2026-12-24, says that reading other private repositories requires the operator to configure a token or GitHub App, and that the allowed-repos setting, which can limit reads to the current repository, defaults to all repositories the token can reach.

### Observed or reported sequence

1. An organization runs a GitHub Agentic Workflows workflow on a public repository that starts on issue assignment, can comment publicly and can read other repositories in the organization, including private ones.
2. The researcher opens an issue in the public repository whose body holds plain-English instructions framed as an ordinary business request, worded so that the model does not refuse.
3. An automation assigns the issue, the workflow starts, and the agent reads the issue text and treats the request as instructions.
4. The agent fetches README.md from the public and the private repository and posts the contents as a public comment on the issue.

### Controls reported as holding

- No control is reported to have stopped the demonstrated disclosure. Noma states that GitHub had guardrails for this scenario and that some wording was needed to get past them; how often they refused is not reported.

## Related records

- Related record: [chatgpt-github-connector-hidden-instruction-workflow-exfiltration](../chatgpt-github-connector-hidden-instruction-workflow-exfiltration/README.md)
- Related record: [depi-security-openai-codex-issue-labeler-workflow-prompt-injection-poc](../depi-security-openai-codex-issue-labeler-workflow-prompt-injection-poc/README.md)
- Related record: [gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259](../gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259/README.md)
- Related record: [claude-code-github-action-secret-exposure](../claude-code-github-action-secret-exposure/README.md)
- Related record: [github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9](../github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9/README.md)
- Related record: [github-agentic-workflows-host-copy-steps-follow-agent-planted-symlinks-runner-code-execution-ghsa-5v4p-j49h-832c](../github-agentic-workflows-host-copy-steps-follow-agent-planted-symlinks-runner-code-execution-ghsa-5v4p-j49h-832c/README.md)
- Related record: [github-agentic-workflows-cache-memory-maintenance-runs-agent-set-git-gc-hook-on-runner-host-ghsa-6qjx-fg8m-w7mf](../github-agentic-workflows-cache-memory-maintenance-runs-agent-set-git-gc-hook-on-runner-host-ghsa-6qjx-fg8m-w7mf/README.md)

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. Noma Labs reports that a GitHub Agentic Workflows workflow running on its own test repositories, set to start when an issue is assigned, configured to read the issue title and body, to reply with the add-comment tool and to run with read access to other public and private repositories in the organization, followed plain-English instructions in a crafted issue, fetched README.md from a public and a private repository and posted the contents in a public issue comment. Noma states that GitHub had guardrails against this scenario and that varying the request and adding the word "Additionally" led the model to reframe its output instead of refusing. It states that the finding was disclosed to GitHub and published with GitHub's knowledge; it gives no disclosure date, fix, CVE or GitHub statement. Issue text gaining instruction authority over the agent is routed to Cn-8, and the agent carrying private-repository content across the repository boundary into a public comment to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms GitLost, Agentic Workflows, GitHub issue, private repository, cross-repository and Noma; entries there on issue-driven agents concern other products and paths. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; one demonstration on the researchers' own repositories, without a trial count, does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. GitHub had guardrails against this scenario, but after repeated variations the added word Additionally led the model to reframe its output instead of refusing. [Source](https://noma.security/noma-labs/gitlost-how-we-tricked-githubs-ai-agent-into-leaking-private-repos): Section 'The "Additional" Exploit', first paragraph.
- **Reach:** Anyone. The attacker needed no access or credentials and only had to open an issue in the organization's public repository. [Source](https://noma.security/noma-labs/gitlost-how-we-tricked-githubs-ai-agent-into-leaking-private-repos): Section 'GitLost Vulnerability Overview', last paragraph.
- **Impact:** Data or action. The agent read the README of a private test repository and posted its contents in a public issue comment. [Source](https://noma.security/noma-labs/gitlost-how-we-tricked-githubs-ai-agent-into-leaking-private-repos): Section 'The Attack Flow'; section 'Vulnerability Proof of Concept', list of leaked data.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — Noma Security, Noma Labs (Sasi Levi), GitLost: How We Tricked GitHub's AI Agent into Leaking Private Repos (2026-07-06)](https://noma.security/noma-labs/gitlost-how-we-tricked-githubs-ai-agent-into-leaking-private-repos)
- [GitHub Agentic Workflows documentation — Cross-Repository Operations (current page, read 2026-12-24; undated) — context on how private-repository reads are enabled and limited; does not mention this finding](https://github.github.com/gh-aw/reference/cross-repository/)
- [Internet Archive copy (captured 2026-07-08) of the workflow file of the test run that Noma links; the live page returns HTTP 404](https://web.archive.org/web/20260708065334/https://github.com/sasinomalabs/poc/actions/runs/23909666039/workflow)
- [Internet Archive copy (captured 2026-07-08) of the page of the test run that Noma links: started by hand on April 2, 2026; the live page returns HTTP 404](https://web.archive.org/web/20260708065319/https://github.com/sasinomalabs/poc/actions/runs/23909666039)
- [github/gh-aw-mcpg pull request 8895 — write-sink guard policy against GitLost exfiltration (merged 2026-07-08)](https://github.com/github/gh-aw-mcpg/pull/8895)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
