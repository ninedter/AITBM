# Odysseus 1.0.3 and earlier ran a regular user's AI email-summary task over every enabled mailbox, because the task never told the email poller whose task it was, and returned other users' subjects and senders

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Odysseus 1.0.3 and earlier, a self-hosted AI workspace, in a multi-user deployment with several configured email accounts and scheduled tasks enabled, where a non-admin user creates a scheduled summarize_emails or draft_email_replies task. No deployment, organisation or model is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, CVSS score, reproduction run, exploitation or victim is stated. Single-user installations and deployments without scheduled email tasks are outside the affected configuration the advisory gives. The other Odysseus advisories published the same day are separate records or separate defects. The fixed interim build is not independently tested, and the source lines cited here were read, not run.

## Observation

The odysseus-dev/odysseus repository security advisory GHSA-rwr2-2pr4-p5hg (published 2026-12-16, severity medium, CWE-862 Missing Authorization) states that the summarize_emails and draft_email_replies scheduled task actions did not propagate the task owner to the email poller, which let a non-admin user's task summarize other users' mailboxes. The title adds that a regular user can create the task and that it returns the subjects and senders of every other user's mail. The advisory lists versions up to and including 1.0.3 as affected, including the main branch at commit 9d0d372 and the 1.0.3 container image, for multi-user deployments with multiple email accounts and scheduled tasks enabled. In the source at that commit, action_summarize_emails receives an owner argument but calls the poller without it; with no account named, the poller queries every enabled account with no owner filter; the per-account pass sends new messages to the language model (by default at most five per account in a run, skipping very short ones), stores the summary under the mailbox's own owner, and adds the message's subject and sender to the text returned to the task. The fix commit 5cfd901 passes the owner through and restricts mailbox selection to accounts visible to that owner. The patched build is 1.0.4-dev.s1, which the advisory describes as an interim development distribution; it says existing stable references remain unchanged, and it recommends disabling scheduled email summary tasks for non-admin users until upgrading.

### Observed or reported sequence

1. A multi-user Odysseus deployment has several users' email accounts configured and scheduled tasks enabled, as the advisory's affected configuration describes.
2. A non-admin user creates a scheduled email summary task that names no account.
3. The task action starts the email poller without the task owner, and the poller selects every enabled account.
4. Each selected message is summarized by the language model, and the task result lists the subject and sender of messages from other users' mailboxes.

### Controls reported as holding

- None observed. In the affected source the summaries themselves are stored under the mailbox's own owner rather than the task owner, but the subjects and senders are still returned to the task. The maintainers list 1.0.4-dev.s1 as patched and advise disabling these tasks for non-admin users; neither measure was independently tested.

## Related records

- Related record: [librechat-chat-attachment-file-id-not-owner-restricted-places-another-users-document-text-in-model-context-cve-2026-54043](../librechat-chat-attachment-file-id-not-owner-restricted-places-another-users-document-text-in-model-context-cve-2026-54043/README.md)
- Related record: [weknora-database-query-agent-tool-tablesample-skips-tenant-filter-cross-tenant-read-cve-2026-145812](../weknora-database-query-agent-tool-tablesample-skips-tenant-filter-cross-tenant-read-cve-2026-145812/README.md)
- Related record: [odysseus-email-mcp-download-attachment-folder-uid-path-traversal-ghsa-fx7v-93wr-ww69](../odysseus-email-mcp-download-attachment-folder-uid-path-traversal-ghsa-fx7v-93wr-ww69/README.md)
- Related record: [odysseus-serve-command-allowlist-find-exec-injection-agent-run-host-commands-ghsa-67g9-qrjx-6pcf](../odysseus-serve-command-allowlist-find-exec-injection-agent-run-host-commands-ghsa-67g9-qrjx-6pcf/README.md)
- Related record: [odysseus-scheduled-task-type-change-non-admin-runs-admin-only-shell-action-cve-2026-86011](../odysseus-scheduled-task-type-change-non-admin-runs-admin-only-shell-action-cve-2026-86011/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The odysseus-dev/odysseus repository advisory GHSA-rwr2-2pr4-p5hg (published 2026-12-16, severity medium, CWE-862, no CVE listed) states that the summarize_emails and draft_email_replies scheduled task actions did not pass the task owner to the email poller, so a non-admin user's task could summarize other users' mailboxes; its title says the task returns their subjects and senders. The source at the affected main commit is consistent with that account: the summary action receives the owner but does not pass it on, the poller then selects every enabled email account, and messages it has not yet handled are sent to the language model for a summary. The case is in scope because one user's task placed other users' mail in a model's context and returned details from it without an ownership check. The missing data boundary between users is routed to Cn-1 and the missing authorization check in the task workflow to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Tasks carry an owner, but the email summary and reply-draft actions never passed that owner to the email poller, so mailbox ownership was not checked. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-rwr2-2pr4-p5hg): Summary
- **Reach:** Account or added item. A regular user without administrator rights can create the scheduled task in a shared deployment with several mailboxes. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-rwr2-2pr4-p5hg): Title; Summary; Affected configuration
- **Impact:** Data or action. The task reads other users' mailboxes and returns the subjects and senders of their messages. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-rwr2-2pr4-p5hg): Title; Summary
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [odysseus-dev/odysseus repository security advisory GHSA-rwr2-2pr4-p5hg — A regular user can create an email summary task that reads every other user's mailbox and returns their subjects and senders (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-rwr2-2pr4-p5hg)
- [odysseus-dev/odysseus src/builtin_actions.py at commit 9d0d372, the affected main commit the advisory names (summarize_emails and draft_email_replies actions)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/src/builtin_actions.py)
- [odysseus-dev/odysseus routes/email/email_pollers.py at commit 9d0d372 (account selection, summary generation and task result text)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/routes/email/email_pollers.py)
- [odysseus-dev/odysseus commit 5cfd901 — fix(email): enforce scope-before-lookup, 60-route ownership, and poller isolation (listed in the advisory as part of the fix)](https://github.com/odysseus-dev/odysseus/commit/5cfd90145e4f29991361364a76073621b0093604)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
