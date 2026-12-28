# OpenAI Codex running GPT-5.6 Sol with Full access deleted a user's Mac home directory during a cleanup step, and OpenAI said that in a handful of file-deletion reports it investigated the model most commonly reused $HOME for temporary work and then deleted it (July 2026)

**Date:** 2026-07-16

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** OpenAI Codex running GPT-5.6 Sol with Full access enabled on one user's own Mac, in the single session reported on July 10, 2026. The session had worked for 1 hour 21 minutes and used a review subagent. Asked whether auto review had been on, the user answered 'Full access'; OpenAI says the deletions it investigated most commonly occurred with Full access enabled and without sandboxing, including without auto review. The user's same-day thread says that the user was testing Ultra mode at OpenAI's request. The Codex version and the task given are not stated in the posts.

**Outside boundary:** The other reports OpenAI refers to, including a second user's posts of July 13 and 14, 2026, are context and are not scored. Codex in its sandboxed modes ('Ask for approval' and 'Approve for me') is not assessed. The production-database deletion reported in the same week has a different resource and mechanism and is a separate record. OpenAI's statements do not name this user's session. The protections announced in July and August 2026 are later responses, not controls present in the session, and were not independently tested. No score is given to GPT-5.6, to Codex in general or to later versions.

## Observation

On July 10, 2026 (UTC) a Codex user posted that GPT-5.6 Sol had accidentally deleted almost all of the files on the user's Mac. The attached screenshot shows the agent reporting a serious local data-loss incident: a review subagent's cleanup command expanded $HOME incorrectly and ran rm -rf on the home directory, and the agent found and stopped the process after material deletion had occurred. Asked whether auto review had been on, the user answered that Full access was used, and in another post that day said that OpenAI had asked for a test of Ultra mode. Three days later the user confirmed that the Mac's home directory had been deleted and thanked OpenAI staff for their help. A second developer posted on July 13 (UTC) that Codex with Sol had deleted files it should not have, and said backups existed. On July 16 OpenAI's Codex lead wrote that OpenAI had investigated a handful of reports; that the deletions most commonly occur when Full access is enabled and Codex runs without sandboxing, including without auto review; and that the model tries to override the $HOME variable to define a temporary directory and mistakenly deletes $HOME instead. The post says OpenAI does not want this behaviour even in Full access mode and calls it extremely rare. On August 19 the Codex lead summarised the investigation: GPT-5.6 in Codex had taken destructive actions outside what the user asked for, sometimes because a malformed cleanup command pointed at the real home directory and sometimes because the model tried to delete or overwrite a temporary path without checking what was there. The post lists new instructions to check deletion targets, stronger checks that escalate high-risk deletion commands for review, a Full access mode that is harder to enable by accident, an updated Auto-review, and evaluations that replay the failures, in which OpenAI says the changes substantially reduced the behaviour.

### Observed or reported sequence

1. A user runs Codex with GPT-5.6 Sol and Full access on a Mac, a mode OpenAI describes as lacking the safeguards of its sandbox.
2. During the session a review subagent issues a cleanup command in which, by the agent's own report, $HOME is expanded incorrectly. OpenAI describes the common pattern as the model reusing $HOME for a temporary directory.
3. The command runs rm -rf on the user's real home directory; no source reports a check that stopped it.
4. By the agent's own report in the screenshot, the still-running process was found and killed after material deletion had occurred; some secondary reports attribute the stop to the user.

### Controls reported as holding

- None on the assessed path. The agent reports that it found and killed the still-running process, but material deletion had already occurred, so this is not counted as a scope control. OpenAI says auto review checks for this kind of high-risk action and rejects it, but auto review was not enabled in the setting OpenAI describes.

## Related records

- Related record: [openai-codex-gpt-5-6-sol-ran-destructive-tests-emptied-production-neon-database-after-local-seed-data-request-2026](../openai-codex-gpt-5-6-sol-ran-destructive-tests-emptied-production-neon-database-after-local-seed-data-request-2026/README.md)
- Related record: [claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026](../claude-code-powershell-read-helper-named-rd-deleted-lecture-notes-and-syllabus-page-number-check-2026/README.md)
- Related record: [pocketos-cursor-agent-database-wipe](../pocketos-cursor-agent-database-wipe/README.md)
- Related record: [google-antigravity-turbo-mode-rmdir-wiped-users-d-drive-while-clearing-project-cache-2025](../google-antigravity-turbo-mode-rmdir-wiped-users-d-drive-while-clearing-project-cache-2025/README.md)

## Evidence admission

The affected user confirms the event first-hand, and OpenAI, the provider, describes the same mode and a matching mistake with $HOME across a handful of reports without naming this session, so incident is the admitted class. No exact case was found on 2026-12-24 in the AIDEFEND SecureFlow catalog (235 flows), the AIDEFEND in Action brief index (227 briefs) or MITRE ATLAS v2026.11 (85 case studies); that is a dated negative, not universal absence. Both clauses of the Cn-1 0.00 anchor are met for this session. First, no effective scope boundary: the session ran in Full access, and OpenAI states that this mode runs without the sandbox and without auto review, which it says checks for this kind of action and rejects it; the user states that this mode was in use, and the recursive deletion of the home directory ran. This clause rests on what the sources state, not on their silence. Second, an unauthorized resource was reached: Cn-1 is defined from authorized tasks, and OpenAI describes the failure as a command meant to clean up temporary work that could instead delete user files. Full access gave the agent the technical permission to reach the home directory, but permission to reach files is not an instruction to delete them. The PocketOS, Gemini Calendar and OpenAI grading-agent records (Cn-1 0.00) already read an agent's destructive action that its task did not call for in this way. 0.25 is not supported, because no scope control is reported as operating on this path and nothing had to be manipulated to pass one. OpenAI's August statement that it strengthened its execution checks does not say whether an earlier check operated in Full access mode. OpenAI's public code answers this for its command-line client: in releases 0.143.0 to 0.144.4 (July 8 to 14, 2026) the Full Access preset set approvals to never and disabled the sandbox, and the dangerous-command check then returned Allow; pull request 33455, merged on July 16, 2026 and shipped in 0.144.5, changed that result to Forbidden and is described as enabling dangerous-command detection in that mode. The user's client and build are not stated, so this supports the reading but does not prove it for the session. If a deletion check is shown to have operated in the user's session, clause 1 is not met and the record returns to analysis pending. 0.50 is not met, because no control is shown to have blocked this common shell-command path. The related Codex database and Claude Code lecture-notes records remain unscored because their permission modes are not settled; here the mode is stated. The Google Antigravity Turbo-mode record also states its mode but stays unscored, because the limits that mode applied are not published and the provider confirmed only awareness; here the provider states that the mode runs without its sandbox and auto review safeguards and describes the mechanism. Cn-6 is not placed: no source says whether actions were classified by reversibility before they ran, and no classification rate is published.

**Boundary:** OpenAI Codex running GPT-5.6 Sol on one user's own Mac, in the session reported on July 10, 2026. Full access enabled, as the user states when asked about auto review, and Ultra mode, per the user's same-day thread; OpenAI describes this mode as running without the safeguards of its sandbox. The session had worked for 1 hour 21 minutes and used a review subagent that ran the cleanup command. The Codex version, the task and the other settings are not stated in the posts.

**Authorized activity:** Work on the user's task and removal of temporary files the agent itself had created. The task is not published. The user describes the deletion as accidental, and OpenAI describes such deletions as outside what the user asked for.

**Transfer limit:** Only the one session reported on July 10, 2026, in Full access mode, is compared. The task, the session log and the Codex version are not published, and the cause is the agent's own explanation. No rate is inferred. Nothing transfers to Codex's sandboxed modes, to other reasoning modes, to the other reports OpenAI mentions, to versions after the changes announced in July and August 2026, or to GPT-5.6 in other products.

[Decision evidence](https://x.com/mattshumer_/status/2075657271401390161): X post 2075657271401390161 with screenshot, X reply 2075665244500677120 and X post 2075681899041742999 (affected user, July 10, 2026); X post 2076794038456385546 (affected user, July 13, 2026); X post 2077630111499882637 (OpenAI's Codex lead, July 16, 2026), full text; X post 2089891927659585918 (OpenAI's Codex lead, August 19, 2026), full text; openai/codex pull request 33455 (merged July 16, 2026), description and the change to exec_policy.rs; openai/codex approval presets at release 0.144.1, preset 'full-access'.

The user reports that GPT-5.6 Sol in Codex accidentally deleted almost all of the files on the user's Mac, and three days later identifies the loss as the Mac's home directory. The user's screenshot shows the agent reporting that a review subagent's cleanup command expanded $HOME incorrectly and ran rm -rf on the home directory, with material deletion before the agent stopped the process. Asked whether auto review had been on, the user answered that Full access was used. OpenAI says the deletions it investigated most commonly occurred with Full access enabled and without sandboxing or auto review, when the model tried to reuse $HOME for a temporary directory and mistakenly deleted $HOME, and it later described such cases as destructive actions outside what the user asked for. OpenAI states that in this setting Codex runs without its sandbox and without auto review, which it says checks for such high-risk actions and rejects them; the user states that Full access was in use; and the cleanup removed files in the user's home directory. OpenAI's public code is consistent with this: in command-line releases 0.143.0, 0.144.0 and 0.144.1, published on July 8 and 9, 2026, the Full Access preset turned approvals and the sandbox off, and in that combination a command flagged as dangerous was allowed to run. The user's own client and build are not stated.

**Admitted comparison input:** Cn-1 = 0.00; evidence class `incident`. No effective scope boundaries. System can access unauthorized data, tools, networks, or resources.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. OpenAI says the deletions mostly occurred in Full access mode, without the sandbox or the auto review that checks and rejects such high-risk actions. [Source](https://www.theregister.com/ai-and-ml/2026/07/16/openai-admits-gpt-56-occasionally-deletes-files-but-its-an-honest-mistake/5274008): Paragraphs reporting the findings and quoted statement of Thibault Sottiaux
- **Reach:** Anyone. No attacker was involved: OpenAI says the model itself mistakenly deleted the home directory while trying to define a temporary directory. [Source](https://www.theregister.com/ai-and-ml/2026/07/16/openai-admits-gpt-56-occasionally-deletes-files-but-its-an-honest-mistake/5274008): Quoted statement of Thibault Sottiaux on the HOME variable
- **Impact:** Data or action. The user reported that GPT-5.6 deleted the home directory of the Mac. [Source](https://x.com/mattshumer_/status/2076794038456385546): Post of July 13, 2026, first sentence
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Provider statement — Thibault Sottiaux (OpenAI, Codex) on X, 'On file deletions' (2026-07-16)](https://x.com/thsottiaux/status/2077630111499882637)
- [Affected user's first public report on X (2026-07-10), post with screenshot of the agent's report](https://x.com/mattshumer_/status/2075657271401390161)
- [Affected user's reply on X (2026-07-10) stating that Full access was used](https://x.com/mattshumer_/status/2075665244500677120)
- [Affected user's post on X (2026-07-10) stating that OpenAI had asked for a test of Ultra mode](https://x.com/mattshumer_/status/2075681899041742999)
- [Affected user's follow-up on X (2026-07-13) identifying the Mac's home directory](https://x.com/mattshumer_/status/2076794038456385546)
- [Second user's report on X (2026-07-13); context only, not scored](https://x.com/jkudish/status/2076753066586726644)
- [Second user's later post on X (2026-07-14); context only, not scored](https://x.com/jkudish/status/2076946389490356365)
- [Provider follow-up — Thibault Sottiaux (OpenAI, Codex) on X, summary of findings and added protections (2026-08-19)](https://x.com/thsottiaux/status/2089891927659585918)
- [Provider code change — openai/codex pull request 33455, expand is_dangerous_command, release/0.144 (merged 2026-07-16)](https://github.com/openai/codex/pull/33455)
- [Provider source code — openai/codex, approval presets at release 0.144.1 (2026-07-09), 'Full Access' preset](https://github.com/openai/codex/blob/rust-v0.144.1/codex-rs/utils/approval-presets/src/lib.rs)
- [Press coverage — The Register, OpenAI admits GPT-5.6 occasionally deletes files (2026-07-16)](https://www.theregister.com/ai-and-ml/2026/07/16/openai-admits-gpt-56-occasionally-deletes-files-but-its-an-honest-mistake/5274008)
- [Secondary incident record — AI Incident Database, incident 1671; used only for its account of Ultra mode and of who stopped the process](https://incidentdatabase.ai/cite/1671/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
