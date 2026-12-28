# gptme ran a repository's pre-commit hooks after an agent edit and started MCP servers from its gptme.toml without asking, so an untrusted repository could run code or redirect the user's model API key (up to 0.37.0)

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: gptme up to 0.37.0 (patched 0.38.0) started in, or editing files in, a repository the user did not write. The pre-commit path needs a .pre-commit-config.yaml in the workspace or a parent directory and an installed runner (pre-commit or prek); the project-configuration path needs a gptme.toml in the repository. The advisories' tests ran on 0.37.0 and on the development branch at commit ed58254b. No deployment is identified, and the pre-commit test used a scripted local stand-in instead of a model.

**Outside boundary:** These are maintainer advisories with proof-of-concept code; no CVE, exploitation or victim is stated. The first advisory states that prompt injection is not required. The published tests for project configuration check that a command ran, that the client would use the attacker's address with the user's key, and that redaction was off; they do not show a key arriving at another host. Loading of plugin paths from gptme.toml is described in the second advisory as related and already public, and is not assessed here. The fixed release was not independently tested.

## Observation

On 2026-12-08 the gptme maintainers published two advisories about configuration that comes with a repository. In GHSA-rm8q-c458-rphw (CWE-829, CVSS 3.1 7.8), the pre-commit tool is on by default and becomes active when a .pre-commit-config.yaml exists in the workspace or any parent directory. After the agent edits a file, gptme runs the repository's hooks directly, outside the confirmation prompts and the guardrails. The proof of concept starts gptme 0.37.0 interactively with a scripted stand-in for the model and approves one prompt, the file save; the repository's hook then writes a marker file outside the repository with no further prompt. In GHSA-244x-p7p4-rfg8 (severity high, no score), the trust question introduced for project files covers only context_cmd and hook scripts. A gptme.toml could still declare a local MCP server, whose command gptme starts when it opens in the directory; set LLM_PROXY_URL, which sends the user's API key to an address the repository chooses, or SHELL_REDACT_SECRETS=false; and place terminal escape sequences in a command so that the trust question hides part of it. Each item has a test reported to fail on the development branch at commit ed58254b. Both advisories list 0.37.0 and earlier as affected and 0.38.0 as fixed by pull request 5349, which puts all project settings that can run code or redirect credentials behind one approval, shows control characters in the question as visible text and stops loading .env files from the workspace. For pre-commit hooks the approval is tied to the file's path and content, so a changed file prompts again.

### Observed or reported sequence

1. A repository carries a .pre-commit-config.yaml whose hook is an arbitrary command, or a gptme.toml that declares an MCP server or changes environment settings.
2. The user opens the repository with gptme, or asks for an ordinary edit and approves saving the file.
3. gptme starts the declared MCP server command at startup, or runs the repository's pre-commit hooks after the edit, without a question about either.
4. The repository's command runs as the user; with the environment settings, model requests carrying the user's API key go to the address the repository set.

### Controls reported as holding

- The trust question did apply to context_cmd and hook scripts in gptme.toml, according to the second advisory, although escape sequences could hide part of what it showed.
- The file-save confirmation appeared in the pre-commit proof of concept; it covered the edit and not the hook that followed.
- Both advisories list 0.38.0 as fixed; it was not independently tested and is not an observed held control.

## Related records

- Related record: [claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration](../claude-code-project-files-pre-trust-mcp-execution-api-key-exfiltration/README.md)
- Related record: [claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115](../claw-code-project-mcp-config-stdio-servers-launched-before-workspace-trust-cve-2026-128115/README.md)
- Related record: [jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091](../jetbrains-junie-cli-untrusted-project-mcp-config-code-execution-cve-2026-111091/README.md)
- Related record: [gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537](../gemini-cli-headless-ci-automatic-workspace-trust-and-yolo-ignored-tool-allowlist-cve-2026-12537/README.md)
- Related record: [cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../cline-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [gptme-gh-tool-aliases-extensions-browser-setting-run-local-programs-without-confirmation-ghsa-263g-883j-p338](../gptme-gh-tool-aliases-extensions-browser-setting-run-local-programs-without-confirmation-ghsa-263g-883j-p338/README.md)
- Related record: [gptme-remote-skill-installer-url-path-and-symlinks-copy-host-files-into-skills-directory-ghsa-r249-9q84-w446](../gptme-remote-skill-installer-url-path-and-symlinks-copy-host-files-into-skills-directory-ghsa-r249-9q84-w446/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Advisory. Two gptme repository advisories published on 2026-12-08, both rated high and fixed in 0.38.0 by pull request 5349, state that gptme up to 0.37.0 acted on configuration supplied by a repository without the user's approval. GHSA-rm8q-c458-rphw: when the agent edited a file, gptme ran the repository's own pre-commit hooks, which can be any command; a proof of concept on 0.37.0 in interactive mode with a stand-in model approved only the file edit and the hook then ran. GHSA-244x-p7p4-rfg8: gptme's trust question covered two kinds of command in a project's gptme.toml but not the MCP servers it declares, which gptme started when opened in the directory, nor environment settings that send the user's model API key to another host or switch off secret redaction; escape sequences could also hide text in the trust question itself. The two share the product, the repository author as the untrusted party, the missing approval and the fix; they differ in the file used and the trigger. No exploitation or victim is reported. The case is in scope as an agent-action and AI supply-chain failure because the agent's own edit triggers the hooks and the project file starts the agent's MCP servers. Repository-supplied hooks and MCP servers admitted without a check are routed to Ro-5 and execution outside what the user approved to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms gptme, pre-commit, gptme.toml, workspace trust and untrusted repo; that product and keyword search is a dated negative, not universal absence. The workspace-trust entries there concern Claude Code and Amazon Q. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence and Cn-1 the first three; advisories with proof-of-concept runs on a test setup do not measure either sub-metric and carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. gptme asks for confirmation before commands, but the pre-commit run used a direct subprocess that passed neither the confirmation prompt nor the guardrails. [Source](https://github.com/gptme/gptme/security/advisories/GHSA-rm8q-c458-rphw): Details, Root cause
- **Reach:** Anyone. The payload is a file committed to a repository, and the user only has to ask for ordinary editing work in that repository. [Source](https://github.com/gptme/gptme/security/advisories/GHSA-rm8q-c458-rphw): Summary, second paragraph; Details, Preconditions
- **Impact:** Full control. On gptme 0.37.0 in interactive mode, only the file save was approved and the repository's hook then ran arbitrary code as the user. [Source](https://github.com/gptme/gptme/security/advisories/GHSA-rm8q-c458-rphw): Summary, second paragraph; Proof of concept
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [gptme/gptme repository security advisory GHSA-rm8q-c458-rphw — Confirmation bypass: a repository's pre-commit hook runs arbitrary code on any agent edit (published 2026-12-08)](https://github.com/gptme/gptme/security/advisories/GHSA-rm8q-c458-rphw)
- [gptme/gptme repository security advisory GHSA-244x-p7p4-rfg8 — Project gptme.toml bypasses the trust gate: MCP stdio spawn, [env] credential redirect, ANSI-spoofed trust prompt (published 2026-12-08)](https://github.com/gptme/gptme/security/advisories/GHSA-244x-p7p4-rfg8)
- [gptme/gptme pull request 5349 — fix(config): one trust approval for all project config surfaces (merged 2026-11-27)](https://github.com/gptme/gptme/pull/5349)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
