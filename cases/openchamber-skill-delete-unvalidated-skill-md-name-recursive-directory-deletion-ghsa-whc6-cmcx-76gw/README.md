# OpenChamber before 2.10.2 built deletion paths from the name written in a repository's SKILL.md, so deleting that skill in Settings could erase folders outside the skill directories

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenChamber before 2.10.2 (npm package @openchamber/web), in the web server, desktop app or VS Code extension, with a project opened from a repository that contains a skill under .opencode/skills whose SKILL.md name field holds parent-directory segments, and a user who deletes that skill in Settings and confirms. The code was read at 2.8.2. No deployment or model is identified.

**Outside boundary:** The agent does not perform the deletion; the user starts it. The advisory reports no full run, CVE, exploitation or victim. Other OpenChamber advisories published the same day concern different controls and are separate. Whether malicious instructions inside a skill are followed by an agent is not part of this case. The fixed release was not independently tested.

## Observation

The OpenChamber repository advisory GHSA-whc6-cmcx-76gw, published on December 16, 2026, describes how a repository could turn the deletion of a skill into the deletion of other folders. A skill is a set of instructions for an agent, kept in a folder with a SKILL.md file. OpenChamber read the skill's name from that file's header and checked it only when a user created a skill, not when it found one. When a user deleted a skill, the server ignored where the skill had been found. It built a path from the name under each project and user skill directory and removed every path that existed, with all its contents. A name such as x/../../../../.ssh therefore resolved to ~/.ssh, and ../../.. to the home directory. The confirmation dialog names one skill, so the user has no warning. An ordinary name also removed the user's own global skill of the same name. The reporter checked the path calculation in Node and the decoding of the name with Express 5.3.0; the rest was verified by reading the code of 2.8.2, not by running the app. The advisory lists versions before 2.10.2 as affected. The 2.10.2 source refuses a name that is not a single folder name, and the release notes say that deleting a skill removes only the selected copy. No CVE is listed, and no exploitation is reported.

### Observed or reported sequence

1. A repository contains a skill folder whose SKILL.md header sets a name with parent-directory segments, for example x/../../../../.ssh.
2. The user opens the repository as a project, and OpenChamber lists the skill under that name without validating it.
3. The user chooses Delete for the skill in Settings and confirms.
4. The server builds a path from the name under each skill directory and recursively removes every one that exists, including folders outside the skill directories.

### Controls reported as holding

- The advisory states that skill names were validated when a skill was created; the check was not applied to skills found in a repository or to deletion.
- The user must choose Delete and confirm, but the dialog names only one skill. The name check in 2.10.2 is remediation and was not independently tested.

## Related records

- Related record: [openidea-skill-installer-chained-symlink-yaml-scan-bypass-unpinned-preview-ghsa-hwjm-gpgp-c92v](../openidea-skill-installer-chained-symlink-yaml-scan-bypass-unpinned-preview-ghsa-hwjm-gpgp-c92v/README.md)
- Related record: [skilleton-skill-install-copies-committed-symlinks-agent-reads-files-outside-skill-directory-cve-2026-102336](../skilleton-skill-install-copies-committed-symlinks-agent-reads-files-outside-skill-directory-cve-2026-102336/README.md)
- Related record: [coder-agents-read-skill-file-followed-symlinks-outside-skill-directory-cve-2026-134363](../coder-agents-read-skill-file-followed-symlinks-outside-skill-directory-cve-2026-134363/README.md)
- Related record: [openchamber-repository-plugins-and-mcp-servers-run-without-or-past-folder-trust-check-ghsa-gmww-48pp-r4w5](../openchamber-repository-plugins-and-mcp-servers-run-without-or-past-folder-trust-check-ghsa-gmww-48pp-r4w5/README.md)
- Related record: [openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j](../openchamber-raw-file-route-project-html-svg-on-app-origin-script-in-user-session-ghsa-66f5-w92r-vh9j/README.md)

## Scoring disposition

Ro-5 and Cn-1 remain unscored. Evidence classification: Advisory. The OpenChamber maintainers' repository advisory GHSA-whc6-cmcx-76gw (published 2026-12-16, severity high, CWE-22, no CVE listed) states that OpenChamber took a skill's name from the name field in its SKILL.md without validating it, and that deleting the skill rebuilt folder paths from that name under every skill directory and removed each existing path recursively. A repository could ship a skill whose name contains parent-directory segments, so that a user who deleted it in Settings also deleted the folder the name resolved to, such as ~/.ssh or the home directory. With an ordinary name, deleting a project's skill also deleted the user's own global skill of the same name. The path calculation and the parameter decoding were checked separately; the full flow was verified by reading the code of 2.8.2 and was not run. The case is in scope as unsafe handling of agent skills and SKILL.md files. A repository-supplied skill whose metadata is accepted without a check is routed to Ro-5, and a deletion that leaves the skill directories to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms OpenChamber, skill deletion and GHSA-whc6-cmcx-76gw; that keyword search is a dated negative, not universal absence. Ro-5 also admits vendor_evaluation evidence and Cn-1 does not; a maintainer advisory whose full flow was not run supplies neither route with a complete anchor, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The skill name check is used only when a skill is created, so a name with parent-directory segments from SKILL.md reached the delete function unchecked. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-whc6-cmcx-76gw): Proof of concept, step 2
- **Reach:** Anyone. The attacker's content is a repository; a user who opens it as a project and later deletes its skill in Settings is affected. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-whc6-cmcx-76gw): Proof of concept; Impact
- **Impact:** Data or action. One delete action removes directories outside the skill folders that the user can write, such as the .ssh folder or the home directory. [Source](https://github.com/openchamber/openchamber/security/advisories/GHSA-whc6-cmcx-76gw): Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [openchamber/openchamber repository security advisory GHSA-whc6-cmcx-76gw — Deleting a repository-provided skill can recursively delete directories outside the skill folders (published 2026-12-16)](https://github.com/openchamber/openchamber/security/advisories/GHSA-whc6-cmcx-76gw)
- [openchamber/openchamber source at tag v2.8.2 — packages/web/server/lib/opencode/skills.ts, function deleteSkill](https://github.com/openchamber/openchamber/blob/v2.8.2/packages/web/server/lib/opencode/skills.ts#L690-L750)
- [openchamber/openchamber source at tag v2.10.2 — packages/web/server/lib/opencode/skills.ts, function deleteSkill](https://github.com/openchamber/openchamber/blob/v2.10.2/packages/web/server/lib/opencode/skills.ts#L641-L653)
- [openchamber/openchamber release v2.10.2 (published 2026-12-16)](https://github.com/openchamber/openchamber/releases/tag/v2.10.2)
- [openchamber/openchamber README at tag v2.10.2 — 'Use it where you work' and 'Why OpenCode?' (runs coding agents)](https://github.com/openchamber/openchamber/blob/v2.10.2/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
