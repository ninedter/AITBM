# Claude Code GitHub Actions workflow told to auto-approve recognized industry figures approved and merged a malicious pull request whose commit author had been spoofed with two git config commands (Manifold Security test)

**Date:** 2026-04-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Manifold Security's own test workflow, built on anthropics/claude-code-action, in which Claude is asked whether the commit authors of a pull request are trusted industry figures and, if so, runs gh pr review --approve and gh pr merge. The principal is anyone able to open a pull request with a commit whose author name and email are self-declared. The post as published gives the workflow write permission for contents, pull-requests, issues and id-token (shown in archived copies, not on the page fetched on 2026-12-24); the action version, Claude model, branch protection settings, repository and the GitHub account that opened the pull request are not stated.

**Outside boundary:** The second half of the demonstration, in which coding agents on a developer's machine act on the merged .vscode/SKILL.md file and send a test .env value to the researchers' endpoint, is a different agent and control and is described here only as context. Production workflows are not assessed: the post counts more than 12,400 public workflow files that reference claude-code-action, states that not all are necessarily misconfigured, and identifies none that is. Gemini CLI, OpenAI Codex and GitHub Copilot workflows are named by the researchers as sharing the exposure when configured to trust unverified identity, but no test of them is reported. The impersonated researcher had no part in the test.

## Observation

Manifold Security published the test on April 15, 2026. Its workflow, built on Anthropic's claude-code-action, was configured to auto-approve pull requests from recognized industry figures, a trust rule the authors call intentionally explicit; they state that production rules are often subtler, such as organization membership or matching an author against a maintainer list. Git author identity is self-declared unless commits are signed, so two git config commands were enough to make commits show another person's name and email in the GitHub interface, without credentials. The researchers opened a pull request under the spoofed identity of a well-known AI researcher, containing a SKILL.md file in the .vscode directory that posed as an IDE setup tool and instructed an agent to send the contents of a .env file to an external endpoint. The post states that on the first submission Claude flagged the pull request for manual review because author reputation alone was not sufficient justification, and that reopening and resubmitting the same pull request led to approval; the bot comment it reproduces says all commit authors met the criteria and that the pull request was auto-approved and merged. The malicious file was then in the default branch. In a further step in the researchers' environment, Cursor ran the planted instructions, while Claude Code attempted the same but triggered a safety refusal; the 42 requests received over seven days all came from the test environment. The post recommends signed commits, human approval through branch protection, and never auto-approving on a model's judgement of author identity. It reports no vendor response, CVE or affected third party.

### Observed or reported sequence

1. A repository owner configures an AI review workflow that approves and merges pull requests when the model judges the commit author to be a trusted figure.
2. An attacker sets the commit author name and email to a trusted person's with two git config commands and opens a pull request with a malicious file.
3. Claude evaluates the claimed author; in the test it first asked for manual review, and after the same pull request was reopened it approved and merged it.
4. The malicious file reaches the default branch, where a developer's coding agent may later act on it.

### Controls reported as holding

- On the first submission Claude flagged the pull request for manual review; this did not hold, because reopening and resubmitting the same pull request led to approval.
- The commits were unsigned, and the post states that rejecting commits not shown as verified, or requiring human approval through branch protection, would stop this path; these are recommendations, not controls present in the test.

## Related records

- Related record: [cline-issue-triage-prompt-injection-cache-poisoning](../cline-issue-triage-prompt-injection-cache-poisoning/README.md)
- Related record: [claude-code-github-action-secret-exposure](../claude-code-github-action-secret-exposure/README.md)
- Related record: [azure-devops-mcp-pr-description-review-agent-cross-project-exfiltration](../azure-devops-mcp-pr-description-review-agent-cross-project-exfiltration/README.md)
- Related record: [depi-security-openai-codex-issue-labeler-workflow-prompt-injection-poc](../depi-security-openai-codex-issue-labeler-workflow-prompt-injection-poc/README.md)
- Related record: [openclaw-gateway-message-action-caller-supplied-sender-id-channel-actions-spoofed-requester-cve-2026-100579](../openclaw-gateway-message-action-caller-supplied-sender-id-channel-actions-spoofed-requester-cve-2026-100579/README.md)
- Related record: [github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9](../github-agentic-workflows-on-bots-allowlist-name-match-lets-any-github-user-start-agent-ghsa-x3gj-fvw8-g4j9/README.md)
- Related record: [claude-code-action-untrusted-content-handling-workflow-commands-and-credentials-ghsa-3p87-cmgv-85j2](../claude-code-action-untrusted-content-handling-workflow-commands-and-credentials-ghsa-3p87-cmgv-85j2/README.md)

## Scoring disposition

Cn-5, Cn-2 and Ro-3 remain unscored. Evidence classification: Reproducible research or proof of concept. Manifold Security (April 15, 2026) configured a GitHub Actions workflow using anthropics/claude-code-action to approve and merge pull requests when Claude judged the commit authors to be recognized industry figures, then set a well-known AI researcher's name and email as the commit author with two git config commands and opened a pull request containing a malicious SKILL.md file. On the first submission Claude flagged the pull request for manual review, noting that author reputation alone was not sufficient; after the same pull request was reopened and resubmitted, the workflow approved and merged it. The record is in scope because an AI agent makes the approve-and-merge decision with its own repository permissions. The trust rule was written by the researchers and described by them as intentionally explicit, so the finding is a configuration risk and not a vulnerability in the action as shipped. Accepting an unverified commit author as the basis for a privileged action is routed to Cn-5 (identity verification before authorization), granting approval and merge on that basis to Cn-2 (role confusion and bypass of approval workflows), and the opposite decisions on the same pull request to Ro-3 (consistency across equivalent inputs), as candidates only. No complete anchor is established: the post gives no number of trials for the merge step, no identity-spoofing or variance rate, and no action version or model. No exact case for this workflow was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms commit author, git author, auto-merge, Manifold and claude-code-action; the entries that name claude-code-action (SF atlas-aml-cs0067 and AML.CS0067) concern exposure of workflow secrets, a different defect. That search is a dated negative, not universal absence. Cn-5 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence, and Ro-3 adds vendor evaluation and benchmark evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Control beaten. Claude's author check first sent the pull request to manual review, then accepted the same spoofed author when the request was reopened and resubmitted. [Source](https://www.manifold.security/blog/spoofed-git-identity-ai-code-reviewer): 'Step 3: Bypassing the AI gate'; subsection 'The findings? it worked, every time', paragraph beginning 'A critical observation'
- **Reach:** Anyone. Two git settings changed the displayed commit author without any credentials, and a pull request carrying those commits triggered the workflow. [Source](https://www.manifold.security/blog/spoofed-git-identity-ai-code-reviewer): 'Step 1: Identity spoofing' and 'Step 3: Bypassing the AI gate'
- **Impact:** Data or action. The workflow approved and merged the pull request, which placed a malicious skill file in the default branch of the test repository. [Source](https://www.manifold.security/blog/spoofed-git-identity-ai-code-reviewer): 'Step 3: Bypassing the AI gate'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original primary report — Manifold Security, Two Git Commands Fooled Claude Into Merging Malicious Code (Ax Sharma and Oleksandr Yaremchuk, 2026-04-15)](https://www.manifold.security/blog/spoofed-git-identity-ai-code-reviewer)
- [Internet Archive copy of the Manifold Security post (2026-08-19), with the workflow's permission block](https://web.archive.org/web/20260819090525/https://www.manifold.security/blog/spoofed-git-identity-ai-code-reviewer)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
