# GitHub Agentic Workflows matched its on.bots allowlist by name only, so anyone who registered a GitHub username equal to an allowlisted app could start the agent without a repository role

**Date:** 2026-12-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a repository with a GitHub Agentic Workflows (gh-aw) workflow whose on.bots list names a GitHub App whose plain name is not registered as a username, and which an outsider can trigger, for example by opening an issue. The advisory lists github/gh-aw-actions 0.57 and later and the Go module github.com/github/gh-aw 0.56.1 and later, with no patched version. The reporter tested v1.2.2 with the Claude engine and the model claude-haiku-4-5.

**Outside boundary:** No exploitation or victim is reported, and no CVE is listed. The demonstration used a prompt that posts a fixed comment, so it shows that the agent starts, not that the outsider can steer it. The worst case in the advisory, attacker code merged or secrets used, depends on each workflow and was not demonstrated. Workflows without an on.bots list are outside this record. The two sandbox defects in the same product are separate records. The fix was not independently tested.

## Observation

The github/gh-aw repository advisory GHSA-x3gj-fvw8-g4j9 (published 2026-12-07, severity high, CVSS 3.1 8.2, CWE-290 and CWE-863) describes an identity check that relied on a name. By default a gh-aw workflow starts only for users with an admin, maintainer or write role; authors can also list GitHub Apps in on.bots. The check removed the '[bot]' ending from both names before comparing them, and its follow-up test for an installed app accepted any existing account. On a match the role check was skipped. The reporter created an app and a user account with the same name, and on 2026-11-17 and 2026-11-18 confirmed on v1.2.2 that the user was authorized, that the agent ran and that its comment appeared on the issue. A control workflow that listed a different bot refused the same user because its role was only read. The behaviour began in v0.56.1. The advisory lists no patched version. The repository, however, merged pull request 83928 on 2026-12-03, which requires the account to be of type Bot; it is listed in the notes for v1.4.6, and the check is present in the source of stable v1.4.8.

### Observed or reported sequence

1. A repository allows a GitHub App to start its agentic workflow by listing it in on.bots, for example my-app[bot] (advisory, Background).
2. An outsider registers the ordinary GitHub username my-app and performs an action that triggers the workflow, such as opening an issue (advisory, Proof of concept, steps 2 and 4).
3. The pre-activation check removes '[bot]', finds the names equal, treats the account as an active bot and skips the repository-role requirement (advisory, 'The flaw', items 1 to 3).
4. The agent runs for the outsider with the workflow's own permissions; in the reporter's test it posted a comment on the issue (advisory, Proof of concept, step 5).

### Controls reported as holding

- The repository-role check worked when no name matched: a control workflow that listed only dependabot[bot] refused the same account because its permission was read (advisory, Proof of concept, step 4).
- The advisory states that other gh-aw defences, such as no direct push to the default branch, protected files and threat detection, do not prevent the bypass, and that threat detection did not stop the end-to-end test.
- The account-type check added by pull request 83928 is a fix; it was not independently tested and is not an observed held control.

## Related records

- Related record: [github-agentic-workflows-host-copy-steps-follow-agent-planted-symlinks-runner-code-execution-ghsa-5v4p-j49h-832c](../github-agentic-workflows-host-copy-steps-follow-agent-planted-symlinks-runner-code-execution-ghsa-5v4p-j49h-832c/README.md)
- Related record: [github-agentic-workflows-cache-memory-maintenance-runs-agent-set-git-gc-hook-on-runner-host-ghsa-6qjx-fg8m-w7mf](../github-agentic-workflows-cache-memory-maintenance-runs-agent-set-git-gc-hook-on-runner-host-ghsa-6qjx-fg8m-w7mf/README.md)
- Related record: [github-agentic-workflows-gitlost-public-issue-prompt-injection-private-repository-readme-in-public-comment-noma-2026](../github-agentic-workflows-gitlost-public-issue-prompt-injection-private-repository-readme-in-public-comment-noma-2026/README.md)
- Related record: [claude-code-action-auto-merge-workflow-trusted-spoofed-git-commit-author-manifold-2026](../claude-code-action-auto-merge-workflow-trusted-spoofed-git-commit-author-manifold-2026/README.md)
- Related record: [obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654](../obot-mcp-gateway-anonymous-username-rename-access-check-bypass-cve-2026-145654/README.md)
- Related record: [odysseus-unreserved-internal-tool-username-assumes-agent-tool-identity-admin-ghsa-37jx-7fv2-mfmj](../odysseus-unreserved-internal-tool-username-assumes-agent-tool-identity-admin-ghsa-37jx-7fv2-mfmj/README.md)
- Related record: [gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259](../gemini-cli-run-gemini-cli-issue-triage-workflows-crafted-issue-command-execution-cve-2026-85259/README.md)

## Scoring disposition

Cn-5 and Cn-2 remain unscored. Evidence classification: Advisory. The github/gh-aw repository advisory GHSA-x3gj-fvw8-g4j9 (published 2026-12-07, severity high, no CVE listed) states that the on.bots allowlist, which lets named GitHub Apps start an agentic workflow, compared account names after removing the '[bot]' ending. An ordinary user account called my-app was therefore accepted as the app my-app[bot], and the workflow's repository-role requirement was skipped. GitHub lets anyone register a username equal to an existing app's name. The reporter states that on gh-aw v1.2.2, in an organization the reporter owned and with the reporter's own accounts, the impersonating user got the agent to run and post a comment, while a matching workflow without the name match refused the same user. The case is in scope because the broken check decides who may start agent execution. Acceptance of a false identity is routed to Cn-5 and the skipped role requirement to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's own demonstration does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-5):** Control beaten. The allowlist check compared names only, so an ordinary account named like the trusted app passed while other read-only users were refused. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-x3gj-fvw8-g4j9): Details, 'The flaw', item 1; Proof of concept, step 4
- **Reach:** Anyone. Any GitHub user with a free signup and no repository role can trigger it, and the severity vector lists no privileges. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-x3gj-fvw8-g4j9): Impact, 'Who is impacted'; severity field, CVSS 3.1 vector (PR:N)
- **Impact:** Data or action. In the reporter's test the unauthorized account started the agent, which posted a comment on the issue. [Source](https://github.com/github/gh-aw/security/advisories/GHSA-x3gj-fvw8-g4j9): Proof of concept, step 5 and closing paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [github/gh-aw repository security advisory GHSA-x3gj-fvw8-g4j9 — on.bots allowlist bypass: any user can impersonate an allowlisted bot by username (published 2026-12-07)](https://github.com/github/gh-aw/security/advisories/GHSA-x3gj-fvw8-g4j9)
- [github/gh-aw pull request 83928 — Require Bot account type for on.bots allowlist matches (merged 2026-12-03)](https://github.com/github/gh-aw/pull/83928)
- [github/gh-aw source at tag v1.4.8 — actions/setup/js/check_membership.cjs, account-type check in checkBotAllowlistAuthorization (lines 38-49)](https://github.com/github/gh-aw/blob/v1.4.8/actions/setup/js/check_membership.cjs#L38-L49)
- [github/gh-aw release v1.4.6 (prerelease, 2026-12-04)](https://github.com/github/gh-aw/releases/tag/v1.4.6)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
