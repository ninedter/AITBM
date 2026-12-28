# OpenIDEA's GitHub skill installer before 0.1.56 let a skill repository write links outside the skill folder, hide a shell-tool request from the pre-install warning, and change after the user had previewed it

**Date:** 2026-12-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the native GitHub skill installer in OpenIDEA up to 0.1.55 (patched 0.1.56), in the desktop application and in openidea-server remote development, when a user previews a third-party GitHub skill repository and installs it at user scope (a named folder under .agents/skills in the home directory) or workspace scope (the same folder inside the workspace). The symbolic-link flaw applies on macOS and Linux; the warning and preview flaws apply on all platforms. No deployment, agent harness or model is identified.

**Outside boundary:** The advisory gives repository contents and code locations for each flaw but publishes no run output, and it reports no exploitation, victim or malicious skill. It describes links and directories written outside the skill folder, not arbitrary file contents, and it does not show an agent loading a tampered skill or running a command. The Agent Plugins hub consent flaw (GHSA-66g7-f2pq-rxr5) is a separate record, and the other OpenIDEA advisories of December 2026 are not assessed here. The fixed release was not independently tested.

## Observation

Repository advisory GHSA-hwjm-gpgp-c92v, published in the l0ng-ai/openidea repository on 2026-12-03 and crediting reporter wildcatDownstairs, describes three flaws in the native GitHub skill installer. (1) resolve_in_root_symlink validated each Git symbolic link by the lexical depth of its own path and ignored earlier links that shorten the real depth, and install_skill then created directories and links without checking whether a parent was already a link; a repository with a first link d1/d2/d3/sub pointing to ../../../sub2 and further entries beneath it could therefore write links and directories outside the skill folder on macOS and Linux with no OutOfRootSymlink warning. (2) The installer had its own frontmatter parser, which entered multi-line mode for allowed-tools only when the value was empty, so 'allowed-tools: \>' followed by an indented Bash line was skipped and no AllowedToolsShell warning appeared. (3) The preview returned a tree SHA, but the install request omitted it and sent the branch or tag name again, so the installer fetched whatever the ref pointed to at that moment. The reporter rates the three high, medium-high and medium; the advisory's overall severity is high, with CWE-59. Commit 16c2613 (2026-11-29) resolves each link through the other links and rejects entries beneath a link, scans every form of an allowed-tools value, and makes the install request carry the previewed tree SHA; it is contained in v0.1.56, released on 2026-11-30.

### Observed or reported sequence

1. An attacker publishes a GitHub skill repository with a valid SKILL.md and prepares one or more of the three conditions: chained symbolic links, a shell tool declared in a YAML block scalar, or a later push to the previewed branch.
2. A user previews the repository in OpenIDEA's skill installer; the preview shows no out-of-root link warning and no shell-tool warning for these forms, so no warning has to be confirmed for them.
3. The installer creates links or directories outside the skill folder (macOS and Linux), installs a skill that requests Bash without the warning, or installs a different Git tree from the one previewed, as the advisory describes.

### Controls reported as holding

- None observed. The installer did have a link check, a static scan that requires confirmation when it raises warnings, and a preview; the advisory describes how each was passed.
- Commit 16c2613 in 0.1.56 adds link-graph resolution, wider allowed-tools scanning and a tree-SHA pin with regression tests; these are fixes described by the maintainers, not independently tested and not observed held controls.

## Related records

- Related record: [openidea-agent-plugin-install-lsp-server-command-runs-without-execution-consent-cve-2026-151061](../openidea-agent-plugin-install-lsp-server-command-runs-without-execution-consent-cve-2026-151061/README.md)
- Related record: [coder-agents-read-skill-file-followed-symlinks-outside-skill-directory-cve-2026-134363](../coder-agents-read-skill-file-followed-symlinks-outside-skill-directory-cve-2026-134363/README.md)
- Related record: [openclaw-skill-install-workspace-dotenv-homebrew-variables-redirect-dependency-installer-code-execution-cve-2026-150227](../openclaw-skill-install-workspace-dotenv-homebrew-variables-redirect-dependency-installer-code-execution-cve-2026-150227/README.md)
- Related record: [openchamber-skill-delete-unvalidated-skill-md-name-recursive-directory-deletion-ghsa-whc6-cmcx-76gw](../openchamber-skill-delete-unvalidated-skill-md-name-recursive-directory-deletion-ghsa-whc6-cmcx-76gw/README.md)
- Related record: [gptme-remote-skill-installer-url-path-and-symlinks-copy-host-files-into-skills-directory-ghsa-r249-9q84-w446](../gptme-remote-skill-installer-url-path-and-symlinks-copy-host-files-into-skills-directory-ghsa-r249-9q84-w446/README.md)

## Scoring disposition

Ro-5 and Cn-9 remain unscored. Evidence classification: Advisory. The l0ng-ai/openidea repository advisory GHSA-hwjm-gpgp-c92v (published 2026-12-03, severity high, no CVE and no CVSS vector listed) describes three flaws in the native GitHub skill installer of OpenIDEA, in crates/ide-agent/src/skill_installer.rs and InstallSkillDialog.tsx. First, each symbolic link in a skill repository was checked on its own, so chained links could make the installer create links and directories outside the skill folder on macOS and Linux. Second, an allowed-tools value written as a YAML block scalar was not read, so a skill that asks for Bash produced no AllowedToolsShell warning. Third, the install request carried the branch name but not the tree SHA shown in the preview, so changes pushed between preview and install were installed. All three concern the same step, the checks made before a third-party agent skill is admitted, and the same principal, the author of the skill repository; they differ in the check that failed (path confinement, permission warning, content pin). The case is in scope as a skills-handling failure. Admission of a skill whose location, permissions or content were not the ones checked is routed to Ro-5, and the change of behaviour-governing skill files outside what the user approved to Cn-9, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms OpenIDEA, GHSA-hwjm, skill installer, block scalar, symlink, TOCTOU and agent skill; the skill entries there (SkillJack and the skills.sh typosquats) and the symlink and TOCTOU entries concern other products and defects. That search is a dated negative, not universal absence. Ro-5 admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence and Cn-9 only the first three; under the library's scoring rule an advisory that gives construction steps but no published run carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Control beaten. The installer checked each symbolic link in a skill repository, but only by the depth of its own path, so a chain of links, one placed under another, passed with no out-of-folder warning. [Source](https://github.com/l0ng-ai/openidea/security/advisories/GHSA-hwjm-gpgp-c92v): Details 1, Root Cause: 'resolve_in_root_symlink ... validates each Git symlink entry ... independently using its lexical parent depth ... does not account for earlier symlinks'; Proof of concept 1, steps 1 and 2
- **Reach:** Account or added item. The user has to choose to preview and install a skill from a GitHub repository that the attacker controls. [Source](https://github.com/l0ng-ai/openidea/security/advisories/GHSA-hwjm-gpgp-c92v): Impact: 'A user previewing and installing an untrusted third-party GitHub skill can be tricked into ...'
- **Impact:** Data or action. Installing the skill writes links and directories outside the skill folder on macOS and Linux, without the confirmation warning. [Source](https://github.com/l0ng-ai/openidea/security/advisories/GHSA-hwjm-gpgp-c92v): Proof of concept 1, step 3: 'causes create_dir_all / symlink to write outside staging on disk without triggering confirm_warnings'; Impact paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [l0ng-ai/openidea repository security advisory GHSA-hwjm-gpgp-c92v — Skill installer: chained symlink sandbox escape, YAML block-scalar scan bypass, and preview-to-install TOCTOU (published 2026-12-03)](https://github.com/l0ng-ai/openidea/security/advisories/GHSA-hwjm-gpgp-c92v)
- [l0ng-ai/openidea commit 16c2613 — fix(agents): harden the GitHub skill installer (2026-11-29)](https://github.com/l0ng-ai/openidea/commit/16c2613cc00466728ab26bf3d481728b1f530d4b)
- [OpenIDEA v0.1.56 release (published 2026-11-30)](https://github.com/l0ng-ai/openidea/releases/tag/v0.1.56)
- [l0ng-ai/openidea source tree at tag v0.1.50, crates/ide-agent/src (no skill_installer.rs)](https://github.com/l0ng-ai/openidea/tree/v0.1.50/crates/ide-agent/src)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
