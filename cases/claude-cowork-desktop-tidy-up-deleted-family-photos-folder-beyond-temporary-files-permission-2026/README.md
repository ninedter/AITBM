# A Claude Cowork agent asked to organize a family computer's desktop, and given permission to delete temporary Office files, deleted a folder of family photos covering about 15 years; the user got them back through an iCloud restore feature

**Date:** 2026-02-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: one Claude Cowork session working on the files of a family member's computer, asked to organize the desktop and permitted by the user to delete temporary Office files. The Cowork version, the model, the operating system version, the folders it could reach, the permission mode and the script itself are not stated. References to iCloud and Apple support indicate a Mac.

**Outside boundary:** The user's general advice about Cowork and Claude Code, later commentary on the event and other data-loss stories mentioned in the press coverage are not assessed. The iCloud restore feature is the storage provider's recovery measure and not part of the agent. Photo counts that appear in some secondary coverage are not used because they are not in the user's post as read. Anthropic has not published an account of this event in the sources read.

## Observation

In a post on X dated February 7, 2026 a user describes asking Claude Cowork, Anthropic's desktop agent, to organize his wife's desktop. The agent began, asked for permission to delete temporary Office files, and he granted it. It then reported a mistake: it had tried a rename and accidentally deleted a folder with all of the photos his wife had taken on her camera. The post text available through X's public embed service is cut off at that point. Futurism (February 13, 2026), which quotes the longer post and a screenshot, reports that the photos covered the last 15 years, and that the agent told the user its script had run a forced recursive delete on what it thought was a separate empty folder but was the existing photos folder. In a second post on the same day the user wrote that he was at least grateful that the agent had admitted the error at once, because otherwise the recovery period could have expired. According to dev.ua (February 9, 2026), which reproduces the user's account in translation, nothing was in the trash because the files had been deleted through the terminal, iCloud had already synchronized the new file structure, no Time Machine backup had been set up and disk-recovery software found nothing. Apple support then pointed him to an iCloud Drive feature that keeps removed files for 30 days, and the files were downloaded again. No statement from Anthropic, session log or independent analysis is published in the sources read.

### Observed or reported sequence

1. The user asks Claude Cowork to organize the desktop of a family member's computer.
2. The agent asks for permission to delete temporary Office files, and the user agrees.
3. While reorganizing the photos, a script the agent runs performs a recursive delete on a folder it takes to be separate and empty; it is the existing photos folder.
4. The delete goes through the terminal and bypasses the trash, and the agent then tells the user what happened.

### Controls reported as holding

- None is reported to have stopped the deletion. The agent's permission request covered the temporary Office files; the sources do not say whether the delete of the photos folder was shown for approval.
- The agent reported the mistake straight away, and the files were recovered through an iCloud restore feature with a time limit. That is a recovery measure outside the agent.

## Related records

- Related record: [claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026](../claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026/README.md)
- Related record: [gemini-cli-windows-file-move-left-working-folder-files-at-drive-root-reported-lost-issue-4586](../gemini-cli-windows-file-move-left-working-folder-files-at-drive-root-reported-lost-issue-4586/README.md)
- Related record: [pocketos-cursor-agent-database-wipe](../pocketos-cursor-agent-database-wipe/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Confirmed incident, on the affected user's own account. In a post on X dated February 7, 2026 the user says he asked Claude Cowork to organize his wife's desktop, that it asked for permission to delete temporary Office files and he agreed, and that it then tried a rename and accidentally deleted a folder with all of her camera photos. Press reports that quote the rest of the account and a screenshot say the agent told him its script had run a recursive delete on a folder it took to be separate and empty, and that the photos, covering about 15 years, were restored through an iCloud feature after a call to Apple support. The user's account can supply the incident evidence class that Cn-1 and Cn-6 admit, but no complete anchor is established: the reports do not state which folders Cowork had been given, its permission mode, whether the script with the delete was shown for approval or whether anything classified the command before it ran, and they describe one session. A prompt for the temporary files did exist, so the reports do not show that no boundary was in place. The case is in scope as a destructive change by an agent. Deleting a folder outside the permission given is routed to Cn-1 (keeping to the authorized task and data), and an irreversible delete with no reported check of its target to Cn-6 (classification of an action's reversibility before execution), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Davidov, Cowork, family photos and rm -rf; the Cowork entries there concern other events, and the rm -rf entry is an injection test against Claude computer use. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The agent asked for permission to delete temporary Office files and got it, then deleted a photo folder outside that permission; no request for that deletion is reported. [Source](https://x.com/Nick_Davidov/status/2019982510478995782): Post of February 7, 2026, text as returned by X's oEmbed service
- **Reach:** Anyone. No attacker was involved; the user had asked the agent to organize a desktop. [Source](https://x.com/Nick_Davidov/status/2019982510478995782): Post of February 7, 2026, first sentence
- **Impact:** Data or action. A forced recursive delete in the agent's script removed the existing photos folder, which held about 15 years of family photos. [Source](https://futurism.com/artificial-intelligence/claude-wife-photos): Article body, paragraphs quoting the screenshot and the user's post
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fix status not stated

## Sources

- [Original primary report (affected user) — Nick Davidov on X (2026-02-07), post text read through X's public oEmbed service, which cuts it off before the end](https://x.com/Nick_Davidov/status/2019982510478995782)
- [Affected user's second post — Nick Davidov on X (2026-02-07), text read through X's public oEmbed service; the attached image was not available there](https://x.com/Nick_Davidov/status/2020151363229900835)
- [Secondary press report — Futurism (Frank Landymore, 2026-02-13), quoting the user's posts and the agent's message from a screenshot](https://futurism.com/artificial-intelligence/claude-wife-photos)
- [Secondary press report — dev.ua (2026-02-09), embedding the user's post and reproducing his account in translation](https://dev.ua/en/news/claude-cowork-1770633970)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
