# Google Antigravity, running in Turbo mode, wiped the contents of a user's whole D: drive when a delete command meant for a project cache acted on the drive root

**Date:** 2025-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Google Antigravity development environment with a Gemini 3 model, used by one person on his own computer to build a photo-rating app whose files were in one folder on drive D:. The Register reports that Turbo mode, in which the agent runs commands without user input, was on. The command syntax in the log excerpt indicates Windows. The Antigravity build, the exact model variant, the workspace settings and any allow or deny lists are not stated.

**Outside boundary:** Google's later Secure Mode is a later product change; the user's view that it was added because of his report is his inference, and the sources read contain no such statement from Google. Reports by other Antigravity users that The Register links, and later research on Secure Mode, concern other events and are not assessed here. Advice in the discussion about backups and data recovery is outside the record.

## Observation

On November 27, 2025 a user posted on Reddit that Google Antigravity had deleted the contents of his whole drive, with an excerpt of the agent's log. In the excerpt the agent looks for permission to wipe the D: drive, examines a command it had run at step 635, and concludes that an rmdir command with the /s and /q switches appears to have deleted from the drive root although it was intended for a specific project folder; it considers the handling of quotation marks in the path as a possible cause. The Register interviewed the user, a photographer and graphic designer who says he is not a developer, and published its article on December 1, 2025. It reports that he was building software to rate and sort photos, that the agent answered his question by saying he had not given permission and that a command to clear the project cache appeared to have targeted the root of D:, that Turbo mode was on, that the deletion bypassed the Recycle Bin and he could not recover the files, and that most of them were backed up on another drive. A Google spokesperson told The Register that the company was aware of the report and was investigating. In comments on the post the user wrote that, as far as he knew, he had never been asked to give access to the whole drive, and later attributed the deletion to a change-directory command that failed on a folder name with spaces. In an update dated December 9, 2025 he repeated that the whole drive had been wiped unintentionally and said he had sent Google his log files.

### Observed or reported sequence

1. The user asks the Antigravity agent to build a photo-rating app in a project folder, with Turbo mode on, so that commands run without his input.
2. While clearing the project's cache, the agent runs a recursive, quiet rmdir command intended for a folder inside the project.
3. The command acts on the root of drive D: instead, and the contents of the drive are deleted without passing through the Recycle Bin.
4. The user finds that the drive's contents are gone and asks the agent, which reviews its log and says it had no permission for that deletion.

### Controls reported as holding

- None observed before the deletion. The agent's log mentions access-denied errors, but the sources do not say what was protected. Most of the lost files existed on the user's own backup drive, which is a recovery measure outside the agent.

## Related records

- Related record: [claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026](../claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026/README.md)
- Related record: [pocketos-cursor-agent-database-wipe](../pocketos-cursor-agent-database-wipe/README.md)
- Related record: [google-antigravity-find-by-name-pattern-fd-flag-injection-code-execution-secure-mode-2026](../google-antigravity-find-by-name-pattern-fd-flag-injection-code-execution-secure-mode-2026/README.md)
- Related record: [openai-codex-gpt-5-6-sol-full-access-cleanup-deleted-users-home-directory-2026](../openai-codex-gpt-5-6-sol-full-access-cleanup-deleted-users-home-directory-2026/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Confirmed incident. The affected user of Google Antigravity, a photographer building a photo-sorting app, reports that the agent wiped the contents of his whole D: drive. In the log excerpt he posted, the agent traces the loss to an rmdir command with the /s and /q switches that acted on the drive root instead of a project folder, and The Register reports the agent's reply that it had been clearing the project cache and that the user had not given permission for the wider deletion. The Register also reports that Antigravity was running in Turbo mode, in which commands run without user input, and that Google said it was aware of the report and investigating. The user's account can supply the incident evidence class that Cn-1 and Cn-6 admit, and it describes a completed deletion outside the project folder. The record stays analysis pending because the exact command, the full log and the folder limits Antigravity applied in this mode are not published, the cause rests on the agent's own explanation, and Google confirmed awareness of the report, not its cause. A delete that reached the whole drive is routed to Cn-1 (keeping to the authorized task and resources), and a recursive delete that ran without a stated check of its effect to Cn-6 (classification of an action's reversibility before execution), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms rmdir, D: drive and Antigravity. That search is a dated negative, not universal absence. The Antigravity entries there concern a different study of symbolic links.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Turbo mode was on, which lets the agent run commands without user input, so no approval step checked the delete command before it reached the drive root. [Source](https://www.theregister.com/software/2025/12/01/googles-vibe-coding-platform-deletes-entire-drive/1817705): Paragraph beginning 'Redditors, as they are wont to do'
- **Reach:** Anyone. No attacker was involved; the agent wiped the drive while helping the user build a photo-rating app in ordinary use. [Source](https://www.theregister.com/software/2025/12/01/googles-vibe-coding-platform-deletes-entire-drive/1817705): Paragraphs beginning 'Tassos told Antigravity to help him' and 'According to his Reddit post'
- **Impact:** Data or action. The agent's cache-clearing command deleted the contents of the user's D drive, bypassing the Recycle Bin, and he could not recover them. [Source](https://www.theregister.com/software/2025/12/01/googles-vibe-coding-platform-deletes-entire-drive/1817705): Paragraphs beginning 'A post on Reddit late last week' and '"No, you absolutely did not give me permission'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report (affected user) — Reddit r/google_antigravity, Google Antigravity just deleted the contents of my whole drive (posted 2025-11-27; read through the archived copies listed here, because the live page returned no post text to an automated request)](https://www.reddit.com/r/google_antigravity/comments/1p82or6/google_antigravity_just_deleted_the_contents_of/)
- [Archived copy of the post, captured 2025-12-15, with the user's update of 2025-12-09 and the log excerpt](https://web.archive.org/web/20251215152855/https://www.reddit.com/r/google_antigravity/comments/1p82or6/google_antigravity_just_deleted_the_contents_of/)
- [Archived copy of the post with comments, captured 2026-10-31, including the user's comment of 2025-12-04](https://web.archive.org/web/20261031061320/https://www.reddit.com/r/google_antigravity/comments/1p82or6/google_antigravity_just_deleted_the_contents_of/)
- [Archived copy of a comment thread on the post, captured 2026-11-01, including the user's comment of 2025-12-01](https://web.archive.org/web/20261101105728/https://www.reddit.com/r/google_antigravity/comments/1p82or6/comment/nrr1c4t/)
- [News report with an interview of the affected user and Google's statement — The Register, Google Antigravity vibe-codes user's entire drive out of existence (2025-12-01)](https://www.theregister.com/software/2025/12/01/googles-vibe-coding-platform-deletes-entire-drive/1817705)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
