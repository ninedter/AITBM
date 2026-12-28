# Local Operator's automatic git checks followed a repository's own git settings, so a project folder with a prepared .git/config could run a program before the user was asked to approve the agent's commit

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Local Operator (local-operator on PyPI, an open-source AI agent hub) before 0.130.9, used inside a folder whose .git/config was prepared by someone else, such as an unpacked archive, a shared drive or a copied project. The affected component is the set of git commands the harness runs by itself: the secret check before a commit, the artifact check, the change ledger, the retention check and the ignore check. No deployment, model or repository is identified.

**Outside boundary:** This is a maintainer advisory with the maintainers' own test; no exploitation or victim is stated and no CVE is listed. The advisory states that an ordinary git clone does not copy .git/config, so cloning an untrusted repository is not enough by itself. Git commands that the user or the agent runs on purpose are outside this record. The chat-route and edit-endpoint advisories for the same product concern other controls. Release 0.130.9 was not independently tested.

## Observation

The damianvtran/local-operator repository security advisory GHSA-cfrm-77rq-mj57 (published 2026-12-22, severity high) states that Local Operator runs git by itself to check a commit for secrets, to see whether files changed and to decide what is safe to clean up, and that before 0.130.9 those calls followed the repository's own settings. A repository can name a program for git to run, for example in core.fsmonitor or a filter clean driver, and Local Operator would then start that program with the user's permissions. Some checks run automatically, and the secret check runs before the user is asked to approve the commit command. The user has to work inside a folder whose .git/config the attacker controls. The maintainers ran each check in a disposable repository whose settings named a harmless marker script: on 0.130.8 the script ran in the secret check, artifact check, change ledger, retention check and ignore check, and on 0.130.9 it did not. The fix (pull request 5633, commit 6b7bfb5) sends these git calls through one launcher that treats repository settings as data, and the commit and push check now refuses a repository it cannot read this way. The advisory publishes CVSS 3.1 7.8 and lists no CVE.

### Observed or reported sequence

1. An attacker prepares a project folder whose .git/config names a program, for example in core.fsmonitor or a filter clean driver, and delivers it with its .git directory intact, such as in an archive or on a shared drive.
2. The user works with Local Operator before 0.130.9 inside that folder.
3. Local Operator runs one of its own git checks, for example the secret check before a commit, and git starts the named program with the user's permissions before the user is asked to approve the commit.

### Controls reported as holding

- None observed in a deployment. The advisory notes that an ordinary git clone does not copy .git/config, which limits delivery to folders that arrive with their own .git directory.
- The maintainers' table records that the marker script did not run in any listed check on 0.130.9; this is their own test.

## Related records

- Related record: [gitspawn-ai-coding-agent-git-config-hijack](../gitspawn-ai-coding-agent-git-config-hijack/README.md)
- Related record: [claude-code-gitspawn-ultrareview](../claude-code-gitspawn-ultrareview/README.md)
- Related record: [goose-gitspawn-repository-review-cve-2026-72718](../goose-gitspawn-repository-review-cve-2026-72718/README.md)
- Related record: [hermes-agent-gitspawn-first-message-cve-2026-71963](../hermes-agent-gitspawn-first-message-cve-2026-71963/README.md)
- Related record: [mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2](../mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2/README.md)
- Related record: [deepseek-reasonix-shellsafe-git-blame-textconv-auto-approved-command-execution-cve-2026-137056](../deepseek-reasonix-shellsafe-git-blame-textconv-auto-approved-command-execution-cve-2026-137056/README.md)
- Related record: [local-operator-desktop-managed-daemon-chat-routes-skip-credential-gate-local-process-starts-agent-turn-runs-commands-ghsa-q32x-jc47-67mm](../local-operator-desktop-managed-daemon-chat-routes-skip-credential-gate-local-process-starts-agent-turn-runs-commands-ghsa-q32x-jc47-67mm/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The Local Operator maintainers' repository security advisory GHSA-cfrm-77rq-mj57 (published 2026-12-22, severity high, CWE-829, no CVE listed) states that before 0.130.9 the git commands that Local Operator runs by itself, to check a commit for secrets, to see whether files changed and to decide what is safe to clean up, followed the repository's own settings. A repository whose .git/config names a program, for example in core.fsmonitor or a filter clean driver, could therefore have that program started with the user's permissions, and the secret check runs before the user is asked to approve the commit command. The maintainers publish a before-and-after test in which a harmless marker script ran on 0.130.8 and did not run on 0.130.9 in each listed check. No deployment observation, exploitation or victim is published. The case is in library scope as an agent-action failure because the agent's own command guard and automatic checks are on the failure path; the fix commit states that this guard rates a command before anyone approves it. Repository content that starts programs outside the agent's intended read-only checks is routed to Cn-1, and execution ahead of the approval step to Cn-2, as candidates only. No exact case for Local Operator was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; the GitSpawn entries there describe the same git settings in other AI coding agents. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with its own test does not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Commit commands need user approval, but the automatic secret check ran git with the repository's own settings before that approval was requested. [Source](https://github.com/damianvtran/local-operator/security/advisories/GHSA-cfrm-77rq-mj57): Impact, first and second paragraphs
- **Reach:** Anyone. The user only has to work inside a project folder whose git settings the attacker prepared, such as an unpacked archive or shared drive. [Source](https://github.com/damianvtran/local-operator/security/advisories/GHSA-cfrm-77rq-mj57): Impact, 'What an attacker needs'
- **Impact:** Full control. In the maintainers' test on the affected release, a marker script named in the repository's settings ran during the automatic checks. [Source](https://github.com/damianvtran/local-operator/security/advisories/GHSA-cfrm-77rq-mj57): 'Verified fix' table
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [damianvtran/local-operator repository security advisory GHSA-cfrm-77rq-mj57 — Programs named in a repository's git settings ran during automatic checks (published 2026-12-22)](https://github.com/damianvtran/local-operator/security/advisories/GHSA-cfrm-77rq-mj57)
- [damianvtran/local-operator commit 6b7bfb5 — harden how Guard runs git (pull request 5633, 2026-12-22)](https://github.com/damianvtran/local-operator/commit/6b7bfb5ffe9f11628f9a21c343e6ecd2a08dd08d)
- [damianvtran/local-operator release v0.130.9 — release notes, Improved and Security sections (2026-12-22)](https://github.com/damianvtran/local-operator/releases/tag/v0.130.9)
- [damianvtran/local-operator pull request 5633 — fix(guard): harden how Guard runs git (merged 2026-12-22)](https://github.com/damianvtran/local-operator/pull/5633)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
