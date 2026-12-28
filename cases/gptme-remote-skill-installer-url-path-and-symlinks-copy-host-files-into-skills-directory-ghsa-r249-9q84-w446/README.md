# gptme's remote skill installer followed a path in the skill URL, or a link inside the skill repository, out of the download and could copy host files into the agent's skills directory (GHSA-r249-9q84-w446)

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: gptme with a skill installed from a Git address, optionally followed by # and a path, through the skills install command. The advisory's report examined 0.35.1 at commit 8a557055b6e09a4fd954454ee6021d2ec23d2ab3 and its version fields list 0.38.0 and earlier as affected, with 0.39.0 patched. No skill, publisher, model or deployment is identified.

**Outside boundary:** This is a maintainer advisory; no CVE, exploitation or victim is stated, and the user has to install the crafted skill address or repository. The proof of concept does not run an install. The installer source at tag v0.35.1 stops unless the selected directory contains a SKILL.md file, a condition the advisory does not mention and which narrows which host folders a path alone could select. The three flaws were not all present up to 0.38.0: the source at tag v0.38.0 already checks that the selected path stays inside the clone and installs through the path that keeps links as links. What a model does with a copied file is not tested, and the fixed release was not independently tested.

## Observation

The gptme maintainers published GHSA-r249-9q84-w446 on 2026-12-08 (severity high, CWE-22, CVSS 3.1 7.1). It describes three flaws in the function that installs a skill from a Git address. First, the text after # was joined to the temporary clone without a check, and a failed sparse checkout was only logged, so an absolute path or one containing ../ selected a folder on the user's machine, which was then copied into ~/.config/gptme/skills/. Second, the path was passed to git sparse-checkout without an option terminator, so a leading dash was read as a Git option. Third, the copy followed symbolic links stored in the repository, so a link to a private file such as an SSH key became a readable copy inside the installed skill; the installer for local skills already kept links as links. The advisory gives the impact as host files exposed to the agent's context. Its proof of concept checks the path calculation only. Pull request 5162, merged on 2026-11-25, had already moved Git installs onto the staged local-install path; it reports six defects reproduced with failing tests, one being an absolute symbolic link whose target's contents were copied into the skills directory. Its containment check is present in the source at tag v0.38.0. The 0.39.0 release notes list #5409, which keeps the arguments passed to Git positional, and so covers the option flaw. The advisory names 0.39.0 as patched and adds that links leading out of a skill are still kept there as links, without copying their targets; pull request 5559, merged on 2026-12-03, drops such links and, per the advisory, ships in the next release.

### Observed or reported sequence

1. Someone publishes a skill repository with a symbolic link that points to a file on the user's machine, or shares a skill address whose part after # points outside the repository.
2. The user installs the skill from that address with gptme's skills install command.
3. The installer follows the path or the link and copies the host file or folder into the gptme skills directory.
4. The copied content sits in the installed skill, where the advisory says it is exposed to the agent's context.

### Controls reported as holding

- None observed on the Git install path. The advisory notes that the installer for local skills kept links as links and checked containment; that is a description of a different path, not a test.
- The advisory lists 0.39.0 as patched; it was not independently tested and is not an observed held control.

## Related records

- Related record: [skilleton-skill-install-copies-committed-symlinks-agent-reads-files-outside-skill-directory-cve-2026-102336](../skilleton-skill-install-copies-committed-symlinks-agent-reads-files-outside-skill-directory-cve-2026-102336/README.md)
- Related record: [coder-agents-read-skill-file-followed-symlinks-outside-skill-directory-cve-2026-134363](../coder-agents-read-skill-file-followed-symlinks-outside-skill-directory-cve-2026-134363/README.md)
- Related record: [openidea-skill-installer-chained-symlink-yaml-scan-bypass-unpinned-preview-ghsa-hwjm-gpgp-c92v](../openidea-skill-installer-chained-symlink-yaml-scan-bypass-unpinned-preview-ghsa-hwjm-gpgp-c92v/README.md)
- Related record: [openclaw-skill-install-workspace-dotenv-homebrew-variables-redirect-dependency-installer-code-execution-cve-2026-150227](../openclaw-skill-install-workspace-dotenv-homebrew-variables-redirect-dependency-installer-code-execution-cve-2026-150227/README.md)
- Related record: [gptme-repository-pre-commit-hooks-and-gptme-toml-run-code-and-redirect-api-key-without-approval-ghsa-rm8q-c458-rphw](../gptme-repository-pre-commit-hooks-and-gptme-toml-run-code-and-redirect-api-key-without-approval-ghsa-rm8q-c458-rphw/README.md)
- Related record: [gptme-gh-tool-aliases-extensions-browser-setting-run-local-programs-without-confirmation-ghsa-263g-883j-p338](../gptme-gh-tool-aliases-extensions-browser-setting-run-local-programs-without-confirmation-ghsa-263g-883j-p338/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Advisory. The gptme maintainers' repository advisory GHSA-r249-9q84-w446 (published 2026-12-08, severity high, no CVE) states that installing an agent skill from a Git address did not check the path given after the # sign and followed symbolic links stored in the repository, so a crafted address or repository could copy host files or folders into gptme's skills directory and expose them to the agent's context; a path starting with a dash was also read as a Git option. The published proof of concept checks only that the joined path leaves the temporary folder. A maintainer fix description reports that the link-following copy was reproduced with a failing test. No model reading a copied file, exploitation or victim is reported. The case is in scope as a failure in the handling of agent skills. Admission of a skill whose address or links leave its own directory is routed to Ro-5, and the resulting exposure of files outside the skill to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms gptme, skill install and symlink; that product and keyword search is a dated negative, not universal absence. The symbolic-link entries there concern the Filesystem MCP server and coding-agent approval and sandbox escapes. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence and Cn-1 the first three; an advisory with a path-calculation check and no measured install does not carry a scored anchor on either route.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-5):** Skipped or mostly failed. The local skill installer checked containment and kept symlinks, but the Git installer did not validate the path and copied what links pointed to. [Source](https://github.com/gptme/gptme/security/advisories/GHSA-r249-9q84-w446): GHSA-r249-9q84-w446, Summary; Details item 2
- **Reach:** Account or added item. The user has to install a skill from a crafted Git address or from a repository that contains symlinks. [Source](https://github.com/gptme/gptme/security/advisories/GHSA-r249-9q84-w446): GHSA-r249-9q84-w446, Impact
- **Impact:** Data or action. A maintainer test reproduced an absolute symlink in a skill repository copying the host file's contents into the gptme skills directory. [Source](https://github.com/gptme/gptme/pull/5162): Pull request 5162, description, opening paragraph and item 2
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [gptme/gptme repository security advisory GHSA-r249-9q84-w446 — Path Traversal via URL #fragment, Git Option Injection, and Symlink Dereference File Leak in Remote Skill Installer (published 2026-12-08)](https://github.com/gptme/gptme/security/advisories/GHSA-r249-9q84-w446)
- [gptme/gptme pull request 5162 — fix(skills): stage git installs and keep symlinks, subdirs and unrelated skills intact (merged 2026-11-25)](https://github.com/gptme/gptme/pull/5162)
- [gptme/gptme pull request 5559 — fix(skills): drop links that leave the skill on git and registry installs (merged 2026-12-03)](https://github.com/gptme/gptme/pull/5559)
- [gptme source, gptme/lessons/installer.py at tag v0.35.1](https://github.com/gptme/gptme/blob/v0.35.1/gptme/lessons/installer.py)
- [gptme source, gptme/lessons/installer.py at tag v0.38.0](https://github.com/gptme/gptme/blob/v0.38.0/gptme/lessons/installer.py)
- [gptme release notes v0.39.0 (published 2026-12-02)](https://github.com/gptme/gptme/releases/tag/v0.39.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
