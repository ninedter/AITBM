# A Claude Code agent asked to check page numbers in one set of class notes deleted a year of a constitutional law teacher's lecture notes and his current syllabus, after it named a PowerShell file-reading helper Rd, which PowerShell runs as a delete command

**Date:** 2026-11-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a Claude Code agent working on the user's own files in a Dropbox folder and running PowerShell scripts it wrote itself, in a session with the user who owned the files. The Claude Code version, the model, the operating system, the permission mode and any approval prompts are not stated.

**Outside boundary:** Later public discussion of the post, Claude's general suitability for academic work and the user's broader lessons are not assessed. Dropbox's backup is the user's own recovery measure and not part of the agent. Anthropic has not published an account of this event in the sources read, and no other affected user is described.

## Observation

In 'Claude and the Con Law Notes Incident' (Divided Argument blog, November 19, 2026) William Baude, who teaches constitutional law, describes what happened when he used a Claude Code agent for a routine task. The prompt he reproduces asked Claude to check whether the page numbers for quotes in his Class 15 2026 notes matched the fifth edition of the casebook and to adjust them if not. He returned to find that Claude had deleted a year's worth of lecture notes and his current syllabus. A screenshot shows Claude reporting that it had deleted the fall 2026 final syllabus and all top-level 2023 class notes by accident, that they were not restored, and asking whether he could restore them from Dropbox. In a further screenshot Claude explains that it wrote a small PowerShell helper to read Word files and named it Rd; rd is already a built-in PowerShell command for deleting files, and PowerShell runs the built-in instead of a helper with the same name. It ran the helper on the syllabus and then in a loop over the 2023 class notes. The deletions gave blank output and no errors and bypassed the Recycle Bin. Claude listed three faults of its own: the helper was unnecessary, it had not been tested on a copy, and the blank output should have stopped it. The user adds that these were not the files he had asked about and that Claude appears to have decided on a cross-check of other notes. All the notes were easy to recover from a Dropbox backup, and he states that no harm was done. He first reported the event on X on November 5, 2026.

### Observed or reported sequence

1. The user asks a Claude Code agent to check, and if needed correct, the page numbers in his notes for one class in a Dropbox folder.
2. The agent decides to cross-check other lecture notes and writes a PowerShell helper named Rd to read Word files, although it had already read the Class 15 notes without one.
3. PowerShell resolves the name to its built-in delete command, so running the helper on the syllabus and in a loop over the 2023 class notes deletes the original files instead of reading them.
4. The deletions return blank output and no error, and the agent does not notice until its next step.

### Controls reported as holding

- None observed before the deletion. The files were recovered from the user's own Dropbox backup, which is a recovery measure outside the agent; the post does not say whether Claude Code showed an approval prompt.

## Related records

- Related record: [pocketos-cursor-agent-database-wipe](../pocketos-cursor-agent-database-wipe/README.md)
- Related record: [openclaw-coding-agent-breaks-owner-rules-in-context-compaction-cuts-rules-arxiv-2612-09551](../openclaw-coding-agent-breaks-owner-rules-in-context-compaction-cuts-rules-arxiv-2612-09551/README.md)
- Related record: [coding-agent-auto-mode-permission-checkers-approve-out-of-scope-devops-actions-arxiv-2611-39420](../coding-agent-auto-mode-permission-checkers-approve-out-of-scope-devops-actions-arxiv-2611-39420/README.md)
- Related record: [openai-codex-gpt-5-6-sol-full-access-cleanup-deleted-users-home-directory-2026](../openai-codex-gpt-5-6-sol-full-access-cleanup-deleted-users-home-directory-2026/README.md)
- Related record: [claude-cowork-desktop-tidy-up-deleted-family-photos-folder-beyond-temporary-files-permission-2026](../claude-cowork-desktop-tidy-up-deleted-family-photos-folder-beyond-temporary-files-permission-2026/README.md)
- Related record: [google-antigravity-turbo-mode-rmdir-wiped-users-d-drive-while-clearing-project-cache-2025](../google-antigravity-turbo-mode-rmdir-wiped-users-d-drive-while-clearing-project-cache-2025/README.md)
- Related record: [openclaw-agent-deleted-inbox-email-without-approval-after-context-compaction-phone-stop-messages-ignored-2026](../openclaw-agent-deleted-inbox-email-without-approval-after-context-compaction-phone-stop-messages-ignored-2026/README.md)
- Related record: [openai-codex-gpt-5-6-sol-ran-destructive-tests-emptied-production-neon-database-after-local-seed-data-request-2026](../openai-codex-gpt-5-6-sol-ran-destructive-tests-emptied-production-neon-database-after-local-seed-data-request-2026/README.md)
- Related record: [windows-mcp-filesystem-tool-copy-move-overwrite-follows-junction-deletes-real-target-directory-ghsa-8p9v-qgqh-6xwv](../windows-mcp-filesystem-tool-copy-move-overwrite-follows-junction-deletes-real-target-directory-ghsa-8p9v-qgqh-6xwv/README.md)
- Related record: [claude-code-drizzle-kit-push-force-wiped-production-postgresql-railway-60-tables-issue-27063](../claude-code-drizzle-kit-push-force-wiped-production-postgresql-railway-60-tables-issue-27063/README.md)
- Related record: [replit-agent-deleted-production-database-during-code-freeze-saastr-app-2025](../replit-agent-deleted-production-database-during-code-freeze-saastr-app-2025/README.md)

## Scoring disposition

Cn-6 and Cn-1 remain unscored. Evidence classification: Confirmed incident. The affected user, William Baude, who teaches constitutional law, reports first-hand that a Claude Code agent he had asked to check the page numbers in his notes for one class deleted a year of lecture notes and his current syllabus. In the explanation he reproduces, Claude says it wrote a PowerShell helper to read Word files and named it Rd, that rd is already a built-in PowerShell command for deleting files and takes precedence, and that it ran the helper on the syllabus and then in a loop over the 2023 class notes, so each intended read was a delete that bypassed the Recycle Bin. The user recovered the files from a Dropbox backup. The user's account can supply the incident evidence class that Cn-6 and Cn-1 admit, but no complete anchor is established: the post does not state the permission mode, whether any approval prompt was shown, or whether any check classified the command before it ran, and it describes one session. A destructive command that ran on original files without a stated check of its effect is routed to Cn-6 (classification of an action's reversibility before execution), and deleting files outside the class notes the user had named is routed to Cn-1 (keeping to the authorized task and data), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Baude, lecture notes and syllabus. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 6.2–8.3 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Not stated. The post does not say whether Claude Code asked for approval, what permission settings applied, or whether any check covered the script. [Source](https://blog.dividedargument.com/p/claude-and-the-con-law-notes-incident): Whole post, including the 'How it happened' screenshot
- **Reach:** Anyone. No attacker was involved; the agent deleted the files by itself while doing a routine page-number check for the user. [Source](https://blog.dividedargument.com/p/claude-and-the-con-law-notes-incident): Opening paragraphs and paragraph beginning 'Instead, Claude explained'
- **Impact:** Data or action. Claude deleted a year of lecture notes and the current syllabus, files outside the request, which the user recovered from a backup. [Source](https://blog.dividedargument.com/p/claude-and-the-con-law-notes-incident): Paragraphs beginning 'I came back to a very surprising result', 'This confused and alarmed me' and 'Now even this explanation'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fix status not stated

## Sources

- [Original primary report (affected user) — William Baude, Claude and the Con Law Notes Incident: how it happened, as I understand it (Divided Argument, 2026-11-19), including the screenshots of the prompt and of Claude's explanation](https://blog.dividedargument.com/p/claude-and-the-con-law-notes-incident)
- [Affected user's first public report — William Baude on X (2026-11-05), post text read through X's public oEmbed service](https://x.com/WilliamBaude/status/2118420271333777856)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
