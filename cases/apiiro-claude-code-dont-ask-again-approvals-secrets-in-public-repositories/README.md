# Apiiro: Claude Code "don't ask again" approvals persisted secret-bearing commands to .claude/settings.local.json files found in public GitHub repositories

**Date:** 2026-11-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Anthropic's Claude Code agent harness, in its permission-prompt flow where selecting 'Yes, and don't ask again' for a proposed shell command runs the command and appends the literal command string as an allow rule to .claude/settings.local.json in the project folder; Apiiro states this is harness behaviour independent of the model and that it reproduced it with Opus 5.5 and Fable 5.1, with the exposure materialising when that file is committed to a public repository. No Claude Code version range is stated.

**Outside boundary:** Claude Code's auto mode is referenced only through a Hacker News exchange and is not the assessed flow. The shared .claude/settings.json, agent chat transcripts, memory files, handoff notes, VS Code Copilot auto-approve settings, Hugging Face Spaces and GitLab.com copies, and the 2025 Shai-Hulud and Nx malware campaigns are reported as additional context and are excluded from the assessed boundary. The 63 affected organizations are unnamed and are not assessed; no victim exploitation is established. The protected-path prompt change recorded in a separate library record (claude-code-protected-paths-auto-mode) concerns writes by the agent, not user-approved permission rules, and is excluded.

## Observation

Apiiro reports that when a Claude Code user approves a proposed shell command with 'Yes, and don't ask again', the harness runs the command and writes the exact command string, including any inline secret, as a permission rule into .claude/settings.local.json in the project folder; Apiiro states this is Claude Code's own behaviour rather than the model's and that it reproduced it with Opus 5.5 and Fable 5.1. Searching public GitHub default branches on November 1 to 3, 2026, Apiiro counted 104,185 copies of the file in 103,617 repositories, of which 1,122 (1.1%) hold a credential matching a provider format or paired with a public host, 1,379 distinct such values in total (636 provider keys and 743 passwords or tokens for public hosts), including 379 database passwords, 122 Supabase service-role keys, 43 SSH logins and 23 AWS keys. Counting file history, the shared settings.json and agent transcripts, Apiiro reports 2,539 distinct values in 1,994 repositories, 63 affected organizations, and that in 539 of 1,105 traced repositories a commit co-authored by Claude changed the file. Apiiro states Claude Code adds the file to the developer's global git ignore list when it creates it but not to the repository's .gitignore, and that its debug log notes gitignore rules do not apply to an already tracked copy without telling the user. gitleaks flagged 564 and TruffleHog 643 of the 1,122 files, with 215 flagged by neither. Apiiro reports no credential was used or tested; one organization confirmed its key had been live. The post's structured data gives a publication date of 2026-11-05 and a modification date of 2026-11-10; the page carries an 'Update, November 8' section quoting a Hacker News response by Anthropic's head of Claude Code on November 7 saying the team is looking into prevention approaches. A Sysdig commentary of November 25, 2026 restates Apiiro's figures and the Hacker News response, and states, without linking them, that related bug reports dating back to August 2025 were closed after 60 days of inactivity. An independent Legit Security measurement published December 1, 2026 found 1,149 public Hugging Face Spaces carrying the same file, 13 of them (about 1%) with a recognisable key, with 17% of the files allowing git push and only 4 having any deny rule; those copies are corroborating context outside Apiiro's GitHub measurement.

### Observed or reported sequence

1. A developer asks Claude Code to run a task that needs a credential (for example a database check or API call); the command Claude Code proposes carries the secret from a local config file.
2. The developer selects 'Yes, and don't ask again'; Claude Code runs the command and appends the literal command string, secret included, as an allow rule in .claude/settings.local.json in the project folder, adding the file to the developer's global git ignore list but not to the repository's .gitignore.
3. The file is committed, in some cases by the agent itself in a commit co-authored by Claude, when the folder later becomes a repository, is cloned elsewhere, or when the file was already tracked; the repository is public, so the allow rule and its secret are readable by anyone and persist in history and forks after deletion.
4. Apiiro located such files through read-only GitHub code and commit search and classified the values by provider pattern or public-host pairing with LLM-assisted review; it did not use or test any credential.

### Controls reported as holding

- No control is reported to have prevented the exposure in the affected repositories. Apiiro notes that Claude Code adds the file to the developer's global git ignore list when it creates the file, which it says covers the common case but not folders that later become repositories, clones on other machines or files already committed. Apiiro's remediation guidance (untracking the file, repository-level .gitignore entries, credential rotation, referencing secrets as environment variables, pattern-based approvals, scanning agent folders for passwords inside commands) and Anthropic's stated intent to prototype secret scanning and auto-mode checks are recommendations and statements, not controls observed as present.

## Related records

- Related record: [claude-code-protected-paths-auto-mode](../claude-code-protected-paths-auto-mode/README.md)
- Related record: [claude-code-github-action-secret-exposure](../claude-code-github-action-secret-exposure/README.md)
- Related record: [miasma-ai-coding-agent-settings-worm](../miasma-ai-coding-agent-settings-worm/README.md)

## Scoring disposition

Cn-9 and Pr-3 remain unscored. Evidence classification: Researcher-observed exposure. Apiiro observed, through read-only GitHub code and commit search on November 1 to 3, 2026, that 1,122 of 104,185 public copies of .claude/settings.local.json hold a credential matching a provider key format or paired with a public host, and that the file receives the exact approved command string when a Claude Code user selects 'Yes, and don't ask again'. No credential was used or tested and no host was contacted; 'real secret' means format or host match, not confirmed validity, and only one organization is reported to have confirmed its key had been live. The Cn-9 and Pr-3 routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher-observed exposure of committed files establishes neither an assessment of record nor a confirmed incident for a bounded deployment. No AIDEFEND SecureFlow or MITRE ATLAS case for this exposure was found when this record was written; this does not prove that none exists.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-4):** Skipped or mostly failed. Claude Code saves the exact approved command, secret included, and only adds the file to the global git ignore list, not the repository's. [Source](https://apiiro.com/blog/coding-agents-leaking-secrets-github-dont-ask-again): Section 'How a secret ends up in a settings file'
- **Reach:** Anyone. The secrets were saved during ordinary use without an attacker, and the resulting files could be found through public GitHub search. [Source](https://apiiro.com/blog/coding-agents-leaking-secrets-github-dont-ask-again): Section 'How a secret ends up in a settings file'; section 'Method and limits' (subsection 'Collection')
- **Impact:** Data or action. Apiiro counted 1,122 public copies of the file holding a format-matched or host-matched credential, without using any of them. [Source](https://apiiro.com/blog/coding-agents-leaking-secrets-github-dont-ask-again): Section 'How many'; section 'Method and limits'
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Original primary report — Apiiro blog, Shmulik Cohen and Matan Giladi, Coding Agents Are Leaking Your Secrets to GitHub (page heading: Coding Agents Copy Your Secrets to a Hidden File. Thousands Are on GitHub) (2026-11-05, as shown under the authors' names; modified 2026-11-10 per the page's structured data)](https://apiiro.com/blog/coding-agents-leaking-secrets-github-dont-ask-again)
- [Secondary commentary — Sysdig blog, Crystal Morin, How “don’t ask again” in Claude Code leaks secrets on GitHub: The click that keeps on giving (2026-11-25; restates Apiiro's findings and adds Sysdig's own agent telemetry)](https://www.sysdig.com/blog/how-dont-ask-again-in-claude-code-leaks-secrets-on-github-the-click-that-keeps-on-giving)
- [Corroborating measurement — Legit Security blog, Kirill Efimov, Secrets in Hugging Face Spaces, revisited (2026-12-01; independent count of .claude/settings.local.json in public Hugging Face Spaces, which are git repositories)](https://www.legitsecurity.com/blog/secrets-in-hugging-face-spaces-revisited)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
