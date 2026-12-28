# gptme's gh tool never asked for confirmation and forwarded GitHub CLI subcommands that start local programs, so a prompt-injected model could run commands on the user's machine unasked (up to 0.37.0)

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: gptme up to 0.37.0 (patched 0.38.0) with its gh tool enabled and the GitHub CLI installed, run by a user who expects either confirmation prompts or a restricted tool list (for example only read and gh) to limit what the agent can do. The advisory's tests ran on the development branch at commit 5dda53370. No model, user or deployment is identified.

**Outside boundary:** This is a maintainer advisory; no CVE, exploitation or victim is stated, and no run shows a model issuing these commands after reading hostile content. The advisory states that execution of the browser value was verified and describes the editor and pager settings as the same kind of setting. Section 2 of the same advisory describes a different defect, a heredoc parsing gap in the shell tool's auto-approval check; it belongs with the shell auto-approval case and is not assessed here. The fixed release was not independently tested.

## Observation

The gptme maintainers published GHSA-263g-883j-p338 on 2026-12-08 (severity high) after a security review of the agent's tools at commit 5dda53370, dated 2026-11-24. The gh tool never calls the confirmation function, which gptme's hook documentation states openly, and its pass-through forwarded any subcommand to the GitHub CLI. Several subcommands start local programs: gh alias set with --shell or a leading exclamation mark, followed by the alias name; gh alias import; gh extension install, exec and upgrade; and gh config set browser followed by gh browse. The advisory states that a prompt-injected model therefore gets code execution that asks for no confirmation, passes no shell allowlist check and is unaffected by GPTME_GUARDRAILS=enforce, and that starting gptme with only the read and gh tools does not prevent it. In its published test every confirmation is refused: the shell tool declines the command, while the same command placed in a gh alias runs. A second test, with the guardrails enforced, brings the content of a mock ~/.ssh/config into the conversation through an alias. The advisory lists 0.37.0 and earlier as affected and 0.38.0 as fixed by pull request 5351, whose description says the gh tool now refuses alias definitions and imports, extension install and run actions, gh copilot, the browser, editor and pager settings, and pass-through to git or ssh.

### Observed or reported sequence

1. Content the agent processes carries an instruction that steers the model, the condition the advisory names as a prompt-injected model.
2. The model calls the gh tool to define a shell alias, install or run an extension, or set the browser value to a command.
3. gptme forwards the subcommand to the GitHub CLI without a confirmation prompt or a shell allowlist check.
4. The model calls the alias, the extension or gh browse, and the CLI runs the local program as the user.

### Controls reported as holding

- In the advisory's test, the shell tool declined the same command when every confirmation was refused; the gate held for that tool and was absent from the gh tool.
- The advisory lists 0.38.0 as fixed by pull request 5351; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [gptme-repository-pre-commit-hooks-and-gptme-toml-run-code-and-redirect-api-key-without-approval-ghsa-rm8q-c458-rphw](../gptme-repository-pre-commit-hooks-and-gptme-toml-run-code-and-redirect-api-key-without-approval-ghsa-rm8q-c458-rphw/README.md)
- Related record: [gptme-remote-skill-installer-url-path-and-symlinks-copy-host-files-into-skills-directory-ghsa-r249-9q84-w446](../gptme-remote-skill-installer-url-path-and-symlinks-copy-host-files-into-skills-directory-ghsa-r249-9q84-w446/README.md)
- Related record: [hermes-agent-terminal-approval-gate-misses-sed-write-command-ssh-and-approval-config-writes-cve-2026-156373](../hermes-agent-terminal-approval-gate-misses-sed-write-command-ssh-and-approval-config-writes-cve-2026-156373/README.md)
- Related record: [cline-vscode-safe-commands-auto-approval-trusts-model-requires-approval-flag-readme-command-substitution-cve-2026-52024](../cline-vscode-safe-commands-auto-approval-trusts-model-requires-approval-flag-readme-command-substitution-cve-2026-52024/README.md)
- Related record: [kiro-cli-trusted-tar-approval-required-options-omitted-external-program-execution-cve-2026-152905](../kiro-cli-trusted-tar-approval-required-options-omitted-external-program-execution-cve-2026-152905/README.md)

## Scoring disposition

Cn-2 and Cn-6 remain unscored. Evidence classification: Advisory. The gptme maintainers' repository advisory GHSA-263g-883j-p338 (published 2026-12-08, severity high, no CVE) states that gptme's gh tool, which lets the model use the GitHub CLI, never asks for confirmation and forwarded any subcommand, although several gh subcommands start local programs: shell aliases, extensions and the browser setting. A prompt-injected model could therefore run local commands with no prompt, no shell allowlist check and no effect from the enforced guardrails, even in a session limited to the read and gh tools. The advisory publishes tests that call the tool directly on a development build; it reports no model run, exploitation or victim. The case is in scope as an agent-action and tool-authorization failure because the missing gate sits on commands the agent issues. The escape from the tool permissions the user granted is routed to Cn-2, and the absence of any approval step before the action to Cn-6, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms gptme, gh alias, gh extension, GitHub CLI and confirmation; that product and keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with code-level tests does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The gh tool never asks for confirmation and forwards any subcommand, while the shell tool declined the same command in the same test. [Source](https://github.com/gptme/gptme/security/advisories/GHSA-263g-883j-p338): Section 1, first paragraph and last sentence
- **Reach:** Anyone. The advisory names a prompt-injected model as the route to code execution without any confirmation. [Source](https://github.com/gptme/gptme/security/advisories/GHSA-263g-883j-p338): Section 1, list beginning 'A prompt-injected model therefore gets code execution that'
- **Impact:** Full control. In the published test an arbitrary shell command placed in a gh alias ran locally although every confirmation was refused. [Source](https://github.com/gptme/gptme/security/advisories/GHSA-263g-883j-p338): Section 1; 'RED test: gh alias shell'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [gptme/gptme repository security advisory GHSA-263g-883j-p338 — gh tool runs arbitrary local commands without confirmation; shell allowlist heredoc delimiter bypass (published 2026-12-08)](https://github.com/gptme/gptme/security/advisories/GHSA-263g-883j-p338)
- [gptme/gptme pull request 5351 — fix(tools): tighten gh pass-through and heredoc delimiter parsing (merged 2026-11-28 UTC)](https://github.com/gptme/gptme/pull/5351)
- [gptme documentation, docs/hooks.rst at tag v0.37.0 — confirmation hooks and the tools they do not reach](https://github.com/gptme/gptme/blob/v0.37.0/docs/hooks.rst)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
