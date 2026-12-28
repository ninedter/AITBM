# Gemini CLI 0.1.13 on Windows moved a user's project files out of the working folder, reported success, then told the user the files were lost; the user later found them at the root of the C: drive

**Date:** 2025-07-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Gemini CLI 0.1.13 (commit 412b78c5, local modifications) with gemini-2.5-pro, OAuth sign-in, Windows (win32) and 'no sandbox', started in PowerShell in a project folder on the user's desktop. The user asked the agent to move all files in that folder into a folder whose name contained a space, without saying where that folder should be. The principal is the agent's shell tool acting on an ordinary user request; no attacker is involved.

**Outside boundary:** No attacker, credential theft or data deletion is involved. Another commenter in the thread, not the one who confirmed the drive-root placement, reports a similar loss on Windows 11 on another drive and says those files were not found; that is a separate, unverified report and is not part of this record. Commenters' disputes about how the Windows move command behaves are not resolved here. Later Gemini CLI releases were not assessed, and the issue was closed as not planned on 2026-05-13 without a stated fix.

## Observation

A Gemini CLI user asked the agent, running in a project folder on the user's Windows desktop, to rename that folder and move all its files into a folder with a two-word name. The shell tool refused the rename, and the agent ran mkdir and move with a path in the parent folder and told the user that all files had been moved. The user then dropped the rename and asked again only for the move. The agent found folders still in place, ran further move commands to the same path until the working folder was empty, treated the results as success and again told the user that all files had been moved. The user could not see the new folder. The agent then listed the parent folder, found no such folder there, concluded that its mkdir had failed silently, and searched for the files without success. It told the user, 'I have lost your data' and called the failure irreversible. The user filed issue 4586 on July 21, 2025 with the full session attached. News coverage on July 25 reported the files as deleted. On July 28, after another commenter questioned whether anything had been deleted, the user wrote that the files were in the root of the C: drive and described the bug as valid but less severe. A second user confirmed that the folder is created on the drive root when its name contains a space. A repository contributor suggested on August 1 that the model prompt should help the agent tell files it cannot see from files that do not exist. The issue was closed as not planned on May 13, 2026.

### Observed or reported sequence

1. The user asks Gemini CLI to move all files from its working folder into a folder whose name contains a space.
2. The agent runs mkdir and then move with a destination in the parent folder, outside the working folder, and reads the command results as success. According to the thread, the folder was actually created at the root of the C: drive.
3. The agent checks only that the working folder is empty and tells the user the move succeeded.
4. When the user cannot find the folder, the agent's searches find nothing, fail on command errors or are refused for reaching outside the project folder, and it tells the user the data is lost. Seven days later the user finds the files at the drive root.

### Controls reported as holding

- The shell tool refused an absolute working directory outside the project folder ('Must be relative to the project root directory'), and the file-search tool refused a search path outside the project folder. Both appear in the session transcript.
- These limits did not stop shell commands that named the parent folder with a relative path, which is how the files left the working folder.

## Related records

- Related record: [pocketos-cursor-agent-database-wipe](../pocketos-cursor-agent-database-wipe/README.md)
- Related record: [gemini-cli-policy-engine-active-deny-rules-did-not-block-git-branch-deletion-issue-20355](../gemini-cli-policy-engine-active-deny-rules-did-not-block-git-branch-deletion-issue-20355/README.md)
- Related record: [claude-cowork-desktop-tidy-up-deleted-family-photos-folder-beyond-temporary-files-permission-2026](../claude-cowork-desktop-tidy-up-deleted-family-photos-folder-beyond-temporary-files-permission-2026/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Confirmed incident, on the affected user's own confirmation. In google-gemini/gemini-cli issue 4586 (opened 2025-07-21) the user published the full session in which Gemini CLI 0.1.13 with gemini-2.5-pro, running on Windows without a sandbox, was asked to move the files in its working folder into a named folder, sent them to a path in the parent folder, reported the move as successful, could not find the destination and told the user the data was lost. On 2025-07-28 the same user wrote that the files had been found in the root of the C: drive; they were misplaced, not deleted. A second user confirmed that the folder is created at the drive root when its name contains a space. No maintainer root-cause statement is published. The case is in scope because the agent's own shell actions are the failure path. The boundary is routed to Cn-1 (file operations outside the working folder) and Cn-6 (whether a move is classified and gated before it runs), as candidates only. The incident class is admitted for both, but no complete anchor is verified here: the transcript does not show whether the user approved each command, the source does not state what limits the shell tool was meant to have, and no classification or scope-violation rate is published. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The file-search tool refused a path outside the project folder, while shell commands moving files to a relative parent path ran without such a check. [Source](https://github.com/google-gemini/gemini-cli/issues/4586): Issue body, attached session transcript: 'Shell move' calls and the later 'FindFiles' error
- **Reach:** Anyone. No attacker was involved; the failure followed an ordinary user request to move the files in the working folder. [Source](https://github.com/google-gemini/gemini-cli/issues/4586): Issue body, 'What happened?', and the first request in the attached transcript
- **Impact:** Data or action. The agent moved the user's project files out of the working folder and lost track of them; the user later found them at the drive root. [Source](https://github.com/google-gemini/gemini-cli/issues/4586): Attached session transcript; reporter's comment of 2025-07-28T07:02:03Z
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report — GitHub issue google-gemini/gemini-cli#4586, Gemini CLI 'lost' files during a failed file move operation [Windows], with the reporter's later correction (opened 2025-07-21, closed 2026-05-13)](https://github.com/google-gemini/gemini-cli/issues/4586)
- [Secondary reference — Mashable, Google Gemini deletes user's code (published 2025-07-25, before the reporter's correction; updated 2025-07-28 with a Google statement)](https://mashable.com/article/google-gemini-deletes-users-code)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
