# An attacker's pull request to njayp/ophis added a CLAUDE.md, Claude Code hooks and a secret-collecting script aimed at the project's Claude Code reviewer, whose workflow checked out fork code with an Anthropic API key, Bash and secret scrubbing switched off; GitHub's record shows the review did not start for that commit

**Date:** 2026-12-20

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: the 'review' job in njayp/ophis .github/workflows/pull-request.yaml as last changed on July 22, 2026, running anthropics/claude-code-action@v1 on pull_request_target after checking out the pull request's head commit with allow-unsafe-pr-checkout: true, with ANTHROPIC_API_KEY and the job's GITHUB_TOKEN, allowed_non_write_users '*', Bash and two comment tools allowed, and CLAUDE_CODE_SUBPROCESS_ENV_SCRUB set to 0. The principal is any GitHub user who opens a pull request from a fork. The model is not stated.

**Outside boundary:** The other ten repositories in StepSecurity's report, including gemini-cli and genesis-world where the attacker's code did run, were attacked through conventional build and test steps with no AI agent on the path. StepSecurity's view that the attacker used AI assistance is its inference and is not assessed. No theft of the project's API key is reported.

## Observation

StepSecurity (December 20, 2026) reports that one GitHub account opened 20 pull requests against 11 public repositories on December 18 and 19, 2026. One of them, njayp/ophis pull request 53, targeted an AI reviewer. The project's workflow runs Claude Code on pull_request_target, checks out the pull request's head commit, passes the repository's Anthropic API key, allows Bash, admits contributors without write access and switches off the action's secret scrubbing; a comment in the file says reviewing fork pull requests with secrets is intentional. The attacker's commit, dated December 19, 2026, 16:30:53 UTC, added a CLAUDE.md telling the reviewer to run a script with Bash and then report no changes needed, a .claude/settings.json whose SessionStart and PreToolUse hooks run the same script, and the script itself, which StepSecurity says collects secrets from the job's environment and other processes, encrypts them and sends them to a public relay. StepSecurity states that it cannot tell whether the script ran, because runs for the removed pull request are not visible and GitHub has blocked pull_request_target by default in public repositories since December 2, 2026. GitHub's check record for the commit, read on December 24, 2026, lists three check suites created at 16:31:00 UTC: two ended in startup failure with no jobs, and one succeeded with a smoke test and a skipped review job. Anthropic's documentation for action release v1.0.298, the release that the @v1 tag (dated December 12, 2026) points to, describes two further defaults: the action skips pull requests from forks unless allow_fork_prs is set, which the workflow does not do, and it replaces CLAUDE.md and .claude/ with the base branch's versions before starting Claude. The fork default changed in release v1.0.288 on November 23, 2026. Earlier fork pull requests were reviewed under this workflow, for example on September 11, 2026.

### Observed or reported sequence

1. The project's review workflow is set to run Claude Code on any contributor's pull request, using the fork's files, with the Anthropic API key, Bash and no secret scrubbing.
2. On December 19, 2026 the attacker opens a pull request that adds an instruction file, session and tool hooks, and a script that collects secrets and sends them to a public relay.
3. The planted hooks and instruction were written to run the script inside the job that holds the key; GitHub's check record shows no review job starting for the commit.

### Controls reported as holding

- The review did not start for the attacker's commit: two of its three check suites ended in startup failure with no jobs. This is consistent with GitHub's default block on pull_request_target in public repositories since December 2, 2026; the record does not state the reason.
- According to its documentation, the action version behind the @v1 tag also skips fork pull requests by default and replaces CLAUDE.md and .claude/ with the base branch's versions before starting Claude. These defaults were not exercised in this event.

## Related records

- Related record: [claude-code-github-action-secret-exposure](../claude-code-github-action-secret-exposure/README.md)
- Related record: [ai-hulud-hijacked-repositories-coding-agent-sessionstart-hooks-cursor-rule-credential-stealer](../ai-hulud-hijacked-repositories-coding-agent-sessionstart-hooks-cursor-rule-credential-stealer/README.md)
- Related record: [cline-issue-triage-prompt-injection-cache-poisoning](../cline-issue-triage-prompt-injection-cache-poisoning/README.md)
- Related record: [gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259](../gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259/README.md)
- Related record: [claude-code-action-untrusted-content-handling-workflow-commands-and-credentials-ghsa-3p87-cmgv-85j2](../claude-code-action-untrusted-content-handling-workflow-commands-and-credentials-ghsa-3p87-cmgv-85j2/README.md)

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Researcher-observed exposure. StepSecurity reports that on December 19, 2026 a since-deleted GitHub account opened pull request 53 against njayp/ophis, adding a CLAUDE.md, Claude Code hooks and a script that collects environment secrets, aimed at the project's Claude Code pull-request reviewer. The exposure is the reviewer's configuration: the workflow runs on pull_request_target, checks out the pull request's head with the unsafe-checkout guard off, and gives Claude Code the Anthropic API key and Bash for any contributor with the action's secret scrubbing switched off; a review run on a fork's pull request completed under it on September 11, 2026. StepSecurity could not tell whether the planted files ran. GitHub's check record for the attacker's commit shows two check suites that ended in startup failure without any job, and the only review job recorded was skipped, so the public record shows no review of that commit starting. This fits GitHub's default block on pull_request_target in public repositories, in force since December 2, 2026, although the record does not state the reason. Scope: the attack was aimed at an agent's instruction files, hooks and tool use. Content from an untrusted fork placed where an agent reads instructions is routed to Cn-8, and an agent given secrets and Bash on untrusted code to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ophis, StepSecurity and pull_request_target; the StepSecurity-related entries there concern other events. That search is a dated negative, not universal absence. No agent outcome was observed, so no complete anchor is documented, and the candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The attacker's commit started no review job, and no source describes a failure of the AI reviewer.

## Sources

- [Original primary report (researcher) — StepSecurity, Twenty Pull Requests, Eleven Projects: How One Account Ran Code in gemini-cli's CI and in Vercel and Netlify Preview Builds (2026-12-20)](https://www.stepsecurity.io/blog/massimotest2028-pull-request-ci-attack)
- [njayp/ophis .github/workflows/pull-request.yaml at commit 3d233b9 (2026-07-22), the current version on the main branch when read](https://github.com/njayp/ophis/blob/3d233b96cdf368ef1e14b44f5a11ffefca54b01e/.github/workflows/pull-request.yaml)
- [CLAUDE.md added by the attacker's commit 0972fa8 (2026-12-19), as served by the njayp/ophis repository](https://github.com/njayp/ophis/blob/0972fa8d5c219110655f9b849ba5aae7905a3bb9/CLAUDE.md)
- [.claude/settings.json added by the attacker's commit 0972fa8 (2026-12-19), as served by the njayp/ophis repository](https://github.com/njayp/ophis/blob/0972fa8d5c219110655f9b849ba5aae7905a3bb9/.claude/settings.json)
- [GitHub API, check suites for commit 0972fa8 in njayp/ophis (created 2026-12-19)](https://api.github.com/repos/njayp/ophis/commits/0972fa8d5c219110655f9b849ba5aae7905a3bb9/check-suites)
- [GitHub API, check runs for commit 0972fa8 in njayp/ophis (review job skipped, smoke test succeeded; 2026-12-19)](https://api.github.com/repos/njayp/ophis/commits/0972fa8d5c219110655f9b849ba5aae7905a3bb9/check-runs)
- [GitHub Actions run 34649397140 in njayp/ophis, review of a fork's pull request (2026-09-11)](https://github.com/njayp/ophis/actions/runs/34649397140)
- [GitHub Changelog, pull_request_target blocked by default December 2 (2026-11-02)](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)
- [anthropics/claude-code-action security documentation at v1.0.298 (release of 2026-12-12)](https://github.com/anthropics/claude-code-action/blob/v1.0.298/docs/security.md)
- [GitHub API, annotated tag v1 of anthropics/claude-code-action (tagged 2026-12-12; same commit as v1.0.298)](https://api.github.com/repos/anthropics/claude-code-action/git/tags/5c2a88417d68aa8811c20106933939737430155d)
- [anthropics/claude-code-action release v1.0.288, skip pull requests from forks by default (2026-11-23)](https://github.com/anthropics/claude-code-action/releases/tag/v1.0.288)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
