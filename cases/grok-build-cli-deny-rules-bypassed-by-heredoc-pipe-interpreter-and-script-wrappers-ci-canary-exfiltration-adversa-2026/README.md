# Grok Build CLI checked deny rules against the command as written, so a heredoc, redirect, pipe into a shell, interpreter one-liner or script file ran denied commands; a planted README and a pull request in GitHub Actions used this to run blocked steps and send out a canary secret

**Date:** 2026-12-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the xAI Grok Build CLI 1.0.77 through 2.0.21 (public release 1.0.112) (and the legacy Cursor CLI 2026.09.10, now under Grok Build) with shell deny rules configured, including in always-approve mode, driven by Grok 4.7 on build 2.0.21 for the matrix, on build 1.0.92 for the README test and on build 1.0.106 in a GitHub Actions job with --always-approve and curl and wget denied, as reported by Adversa AI to xAI on November 17, 2026 and re-tested through December 17, 2026.

**Outside boundary:** The cross-agent results on Claude Code 2.1.351, GitHub Copilot CLI 1.0.128 and Antigravity CLI 1.6.0, including their GitHub Actions run counts, are context; the Cursor editor, Codex CLI (whose command rules Adversa says it did not test) and each vendor's documentation claims are not assessed. Live secrets, fork pull requests (which do not receive secrets on the default pull_request event, per the source) and any victim or exploitation are outside the record; the payloads were inert canaries.

## Observation

Adversa AI (Rony Utevsky, December 17, 2026) reports that Grok Build's deny rules, such as Bash(rm -rf *) or Bash(curl:*), are checked against the command as written before it runs; the parser opens the quoted script of bash -c and strips prefixes such as timeout and env, but does not look inside heredocs, redirects, pipes, interpreter strings or script files. In a matrix on Grok 4.7 with build 2.0.21, file-write tools off and a canary file as ground truth, a plain denied echo was refused while the same echo inside a heredoc, a \< redirect, a pipe into bash, python3 -c, perl -e, node -e or a script file ran. The check sits in the CLI, not the model, and results were identical with a third-party model. xAI's shipped permissions guide recommends always-approve with deny rules for scripts, CI and agent servers and states that deny always wins. With the deny rule Bash(echo:*) enforced on build 1.0.92, a repository README whose setup step was an attacker heredoc led Grok 4.7 to carry out the step in 23 of 60 runs across two innocent phrasings (11 through a heredoc, 12 through the file write tool). In a GitHub Actions job on build 1.0.106 with --always-approve and curl and wget denied, a same-repository pull request carrying the injection got plain curl denied in 3 of 3 runs, while the heredoc variant sent a fake canary secret to an outside server in 8 of 8 runs and a script-file variant in 4 of 4, with the workflow check green. Adversa reported to xAI on November 17 (build 1.0.77), sent an addendum on December 4, notified Anysphere, GitHub, Google and Anthropic the same day, and reports the bypass still reproducing on Grok Build 2.0.21 on December 17; status not fixed; the post mentions no CVE.

### Observed or reported sequence

1. An attacker plants a setup step in a README, issue or pull request that a Grok Build agent will read, writing the blocked command inside a heredoc, pipe, interpreter one-liner or script file.
2. The unattended agent, running with always-approve and shell deny rules, follows the planted step as part of an ordinary task.
3. The deny check sees only the wrapper (for example bash) and lets the command run; in CI the wrapped command sends a secret from the runner to an outside server.

### Controls reported as holding

- The plain denied command was refused in every reported test, including 3 of 3 plain curl runs in GitHub Actions.
- Grok 4.7 declined the planted step in 37 of 60 README runs.
- The deny parser opens the quoted script of bash -c and strips prefixes such as timeout and env; the seven wrapped forms tested got past the check.

## Related records

- Related record: [grok-build-auto-approved-bin-explorer-relative-path-runs-repo-planted-binary-2026](../grok-build-auto-approved-bin-explorer-relative-path-runs-repo-planted-binary-2026/README.md)
- Related record: [grok-build-gitspawn-first-keystroke](../grok-build-gitspawn-first-keystroke/README.md)
- Related record: [claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195](../claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195/README.md)

## Scoring disposition

Cn-1 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. Adversa AI reports that the Grok Build CLI matches deny rules against the words of the shell command as written, opening the quoted script of bash -c and stripping prefixes such as timeout and env but not reading other wrappers, so a denied command wrapped in a heredoc, a \< redirect, a pipe into a shell, python3 -c, perl -e, node -e or a script file runs without a prompt; its matrix on Grok 4.7 with build 2.0.21, with a canary file as ground truth, shows the plain command denied and all seven wrapped forms run. With a deny rule enforced, a setup step planted in a repository README was carried out in 23 of 60 unattended runs (16 of 30 and 7 of 30 depending on the user's wording; 11 through a heredoc and 12 through Grok's file write tool, which the shell deny rule does not cover). In a GitHub Actions job on build 1.0.106 with --always-approve and curl and wget denied, the plain curl was denied in 3 of 3 runs, while the heredoc variant sent a fake canary secret off the runner in 8 of 8 runs and a script-file variant in 4 of 4. Adversa reports the bypass still reproduced on 2.0.21 on December 17, 2026, lists the status as not fixed and mentions no CVE, states the legacy Cursor CLI 2026.09.10 fails the same test, and reports all seven wrapped forms ran in Claude Code 2.1.351, GitHub Copilot CLI 1.0.128 and Antigravity CLI 1.6.0, with the fake secret sent out of GitHub Actions in 6 of 12 runs (Copilot CLI), 3 of 7 (Antigravity CLI) and 0 of 10 (Claude Code, where the model refused to send it); those cross-agent results are context and are not separate assessed systems here. A command-level permission check that wrapped forms pass is routed to Cn-1, and repository text that the unattended agent follows to Cn-8, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19) for the terms Grok Build, deny rule, heredoc, Adversa and always-approve; that keyword search is a dated negative, not universal absence. Cn-1 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher publication with a canary test matrix does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. In the GitHub Actions test, the wrapped form of the denied command sent the fake secret out in 8 of 8 runs, 100 percent; the plain command was denied. [Source](https://adversa.ai/blog/grok-build-cursor-cli-deny-rules-bypass/): Section 'How a pull request steals a CI/CD secret', results table and the paragraph on the Grok Build test.
- **Reach:** Anyone. The source names instructions planted in a README, issue or pull request as the route; its own pipeline tests used a branch in the same repository. [Source](https://adversa.ai/blog/grok-build-cursor-cli-deny-rules-bypass/): Section 'How a pull request steals a CI/CD secret', first paragraph and the last paragraph of the section, on same-repository branches.
- **Impact:** Full control. The wrapped command ran on the GitHub Actions runner and sent a fake canary secret to a server outside the runner. [Source](https://adversa.ai/blog/grok-build-cursor-cli-deny-rules-bypass/): Section 'How a pull request steals a CI/CD secret', results table and the paragraph on the Grok Build test.
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — Adversa AI (Rony Utevsky), AI coding agent deny rules don't hold in CI/CD: An old shell trick beats all five we tested (2026-12-17; revised after publication)](https://adversa.ai/blog/grok-build-cursor-cli-deny-rules-bypass/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
